## References & Resources

* http://sleuthkit.org/
  + basics: http://wiki.sleuthkit.org/index.php?title=FS_Analysis
  + cases: http://wiki.sleuthkit.org/index.php?title=Case_Studies
* https://github.com/ohader/incubator/wiki/Resources/small-disk.img.gz as used further down on this page (`gunzip small-disk.img.gz` downloaded file)

## Action dates for this "case"

* around `Sun Aug  2 06:00:00 UTC 2020` to `Sun Aug  2 08:00:00 UTC 2020`

## Final filesystem contents (`tree . -Ds`)

```
/small/
├── [       1437 Aug  2 06:57]  HISTORY.md
├── [       4096 Aug  2 06:52]  downloads
│   └── [   28467603 Jul 28 08:51]  typo3_src-10.4.6.tar.gz
├── [       4096 Aug  2 06:55]  logs
│   ├── [       4105 Aug  2 06:55]  sequence.log
│   ├── [       4092 Aug  2 06:43]  sequence.log.1
│   └── [        533 Aug  2 06:46]  sequence.log.2.gz
└── [      16384 Aug  2 06:31]  lost+found
```

## Export data

First it's required to find out the current device holding our data, `df`, `lsblk` and `mount` are good candidates to identify that information.

```
df -h

Filesystem      Size  Used Avail Use% Mounted on
udev            445M     0  445M   0% /dev
tmpfs            98M  1.2M   97M   2% /run
/dev/sda9        93M   28M   59M  32% /small/  <-- device that needs to be exported
tmpfs           488M     0  488M   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           488M     0  488M   0% /sys/fs/cgroup
```

Using `dd` to duplicate the device and store it as a file so it can be used/analyzed later.

```
dd if=/dev/sda9 of=/small-disk.img bs=1M status=progress
```

## Analyze what happened

Directory `/small-forensics` is created to keep track of our results (just to have it located at one place).

```
mkdir /small-forensics
cd /small-forensics
```

-----

`fls` creates basically a timeline of changes on the filesystem level (`ils` as a "counterpart" does it on the *inode* level)

```
fls -r -m /small /small-disk.img > timeline.fls
less timeline.fls
```

The result looks like this, field in that file are separated by pipes `|`, interesting files are
* 3rd (after filename) containing *inode* reference
* 5th/6th containing file uid/gid
* 7th containing file-size (when this is greater than `0` chances are good)
* 8th+ file timestamps

```
1/2                /3 /4           /5/6/7    /8         /9         /10

0|/small/lost+found|11|d/drwx------|0|0|16384|1596351394|1596349873|1596349873|0
0|/small/logs|12|d/drwxr-xr-x|0|0|4096|1596351388|1596351358|1596351358|0
0|/small/logs/sequence.log|15|r/rrw-r--r--|0|0|4105|1596353953|1596351347|1596351347|0
0|/small/logs/sequence.log.1|14|r/rrw-r--r--|0|0|4092|1596350793|1596350634|1596350634|0
0|/small/logs/removed.log (deleted)|19|r/rrw-r--r--|0|0|0|1596351332|1596351358|1596351358|0
0|/small/logs/sede1bXCx (deleted-realloc)|15|r/rrw-r--r--|0|0|4105|1596353953|1596351347|1596351347|0
0|/small/logs/sequence.log.2.gz|17|r/rrw-r--r--|0|0|533|1596350793|1596350793|1596350797|0
0|/small/downloads|16|d/drwxr-xr-x|0|0|4096|1596351394|1596351167|1596351167|0
0|/small/downloads/typo3_src-10.4.6.tar.gz|18|r/rrw-r--r--|0|0|28467603|1596350897|1595926281|1596350897|0
0|/small/downloads/typo3_src-10.4.0.tar.gz (deleted)|19|r/rrw-r--r--|0|0|0|1596351332|1596351358|1596351358|0
0|/small/.HISTORY.md.swp (deleted)|13|r/rrw-r--r--|0|0|0|1596351412|1596351412|1596351432|0
0|/small/HISTORY.md|21|r/rrw-r--r--|0|0|1437|1596351743|1596351432|1596351432|0
0|/small/$OrphanFiles|25601|V/V---------|0|0|0|0|0|0|0
0|/small/$OrphanFiles/OrphanFile-20 (deleted)|20|-/rrw-r--r--|0|0|0|1596350969|1596351060|1596351060|0
```

`mactime` transforms the information in a more readable format and allow to narrow date/time range - from documentation
* `[DATE]: starting date (yyyy-mm-dd) or range (yyyy-mm-dd..yyyy-mm-dd)`
* `[DATE]: date with time (yyyy-mm-ddThh:mm:ss), using with range one or both can have time`

```
mactime -b timeline.fls 2020-08-02T06:00:00

Sun Aug 02 2020 06:31:13    16384 m.c. d/drwx------ 0        0        11       /small/lost+found
Sun Aug 02 2020 06:43:54     4092 m.c. r/rrw-r--r-- 0        0        14       /small/logs/sequence.log.1
Sun Aug 02 2020 06:46:33     4092 .a.. r/rrw-r--r-- 0        0        14       /small/logs/sequence.log.1
                              533 ma.. r/rrw-r--r-- 0        0        17       /small/logs/sequence.log.2.gz
Sun Aug 02 2020 06:46:37      533 ..c. r/rrw-r--r-- 0        0        17       /small/logs/sequence.log.2.gz
Sun Aug 02 2020 06:48:17 28467603 .ac. r/rrw-r--r-- 0        0        18       /small/downloads/typo3_src-10.4.6.tar.gz
Sun Aug 02 2020 06:49:29        0 .a.. -/rrw-r--r-- 0        0        20       /small/$OrphanFiles/OrphanFile-20 (deleted)
Sun Aug 02 2020 06:51:00        0 m.c. -/rrw-r--r-- 0        0        20       /small/$OrphanFiles/OrphanFile-20 (deleted)
Sun Aug 02 2020 06:52:47     4096 m.c. d/drwxr-xr-x 0        0        16       /small/downloads
Sun Aug 02 2020 06:55:32        0 .a.. r/rrw-r--r-- 0        0        19       /small/downloads/typo3_src-10.4.0.tar.gz (deleted)
                                0 .a.. r/rrw-r--r-- 0        0        19       /small/logs/removed.log (deleted)
Sun Aug 02 2020 06:55:47     4105 m.c. r/rrw-r--r-- 0        0        15       /small/logs/sede1bXCx (deleted-realloc)
                             4105 m.c. r/rrw-r--r-- 0        0        15       /small/logs/sequence.log
Sun Aug 02 2020 06:55:58     4096 m.c. d/drwxr-xr-x 0        0        12       /small/logs
                                0 m.c. r/rrw-r--r-- 0        0        19       /small/downloads/typo3_src-10.4.0.tar.gz (deleted)
                                0 m.c. r/rrw-r--r-- 0        0        19       /small/logs/removed.log (deleted)
Sun Aug 02 2020 06:56:28     4096 .a.. d/drwxr-xr-x 0        0        12       /small/logs
Sun Aug 02 2020 06:56:34    16384 .a.. d/drwx------ 0        0        11       /small/lost+found
                             4096 .a.. d/drwxr-xr-x 0        0        16       /small/downloads
Sun Aug 02 2020 06:56:52        0 ma.. r/rrw-r--r-- 0        0        13       /small/.HISTORY.md.swp (deleted)
Sun Aug 02 2020 06:57:12        0 ..c. r/rrw-r--r-- 0        0        13       /small/.HISTORY.md.swp (deleted)
                             1437 m.c. r/rrw-r--r-- 0        0        21       /small/HISTORY.md
Sun Aug 02 2020 07:02:23     1437 .a.. r/rrw-r--r-- 0        0        21       /small/HISTORY.md
Sun Aug 02 2020 07:39:13     4105 .a.. r/rrw-r--r-- 0        0        15       /small/logs/sede1bXCx (deleted-realloc)
                             4105 .a.. r/rrw-r--r-- 0        0        15       /small/logs/sequence.log
```

We're just focussing on deleted entries using `grep` to extract them (side-note `fls -d` would have allow to limit to deleted inodes only)

```
mactime -b timeline.fls 2020-08-02T06:00:00 | grep deleted

Sun Aug 02 2020 06:49:29        0 .a.. -/rrw-r--r-- 0        0        20       /small/$OrphanFiles/OrphanFile-20 (deleted)
Sun Aug 02 2020 06:51:00        0 m.c. -/rrw-r--r-- 0        0        20       /small/$OrphanFiles/OrphanFile-20 (deleted)
Sun Aug 02 2020 06:55:32        0 .a.. r/rrw-r--r-- 0        0        19       /small/downloads/typo3_src-10.4.0.tar.gz (deleted)
                                0 .a.. r/rrw-r--r-- 0        0        19       /small/logs/removed.log (deleted)
Sun Aug 02 2020 06:55:47     4105 m.c. r/rrw-r--r-- 0        0        15       /small/logs/sede1bXCx (deleted-realloc)
                                0 m.c. r/rrw-r--r-- 0        0        19       /small/downloads/typo3_src-10.4.0.tar.gz (deleted)
                                0 m.c. r/rrw-r--r-- 0        0        19       /small/logs/removed.log (deleted)
Sun Aug 02 2020 06:56:52        0 ma.. r/rrw-r--r-- 0        0        13       /small/.HISTORY.md.swp (deleted)
Sun Aug 02 2020 06:57:12        0 ..c. r/rrw-r--r-- 0        0        13       /small/.HISTORY.md.swp (deleted)
Sun Aug 02 2020 07:39:13     4105 .a.. r/rrw-r--r-- 0        0        15       /small/logs/sede1bXCx (deleted-realloc)

                             ^^^^ file size                         ^^^^ inode reference
```

Having a sorted timeline helps to see what actually happened - however the outlined file size values don't look good currently - a different approach needs to be taken here.

##

... to be continued ...