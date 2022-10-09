# Welcome to the rock_emmc wiki!

## Speed Test
EMMC Chip: 江波龙 32G/FORESEE NCEMASLD-32G 
```
root@rock-3a:~# sh fio2.sh
write: (g=0): rw=write, bs=(R) 1024KiB-1024KiB, (W) 1024KiB-1024KiB, (T) 1024KiB-1024KiB, ioengine=libaio, iodepth=4
...
fio-3.25
Starting 30 processes
Jobs: 11 (f=8): [_(2),W(1),_(2),W(1),_(1),W(1),_(1),W(1),_(1),W(1),_(1),f(1),_(3),W(2),f(1),_(2),f(1),_(1),W(1),_(5)][10.1%][w=119MiB/s][w=118 IOPS][eta 09m:14s]
write: (groupid=0, jobs=30): err= 0: pid=825: Sun Oct  9 10:18:55 2022
  write: IOPS=100, BW=100MiB/s (105MB/s)(6089MiB/60837msec); 0 zone resets
    slat (usec): min=267, max=1371.4k, avg=213781.45, stdev=215310.20
    clat (msec): min=16, max=3542, avg=974.16, stdev=454.33
     lat (msec): min=21, max=3810, avg=1187.95, stdev=546.44
    clat percentiles (msec):
     |  1.00th=[   74],  5.00th=[  180], 10.00th=[  342], 20.00th=[  584],
     | 30.00th=[  751], 40.00th=[  877], 50.00th=[  995], 60.00th=[ 1099],
     | 70.00th=[ 1217], 80.00th=[ 1334], 90.00th=[ 1502], 95.00th=[ 1670],
     | 99.00th=[ 2106], 99.50th=[ 2500], 99.90th=[ 3071], 99.95th=[ 3205],
     | 99.99th=[ 3540]
   bw (  KiB/s): min=60812, max=454337, per=100.00%, avg=127356.54, stdev=2740.54, samples=2887
   iops        : min=   30, max=  433, avg=107.60, stdev= 2.73, samples=2887
  lat (msec)   : 20=0.02%, 50=0.36%, 100=1.63%, 250=5.22%, 500=8.56%
  lat (msec)   : 750=14.30%, 1000=20.76%, 2000=47.84%, >=2000=1.31%
  cpu          : usr=0.25%, sys=0.19%, ctx=10699, majf=0, minf=698
  IO depths    : 1=0.5%, 2=1.0%, 4=98.5%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,6089,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=4

Run status group 0 (all jobs):
  WRITE: bw=100MiB/s (105MB/s), 100MiB/s-100MiB/s (105MB/s-105MB/s), io=6089MiB (6385MB), run=60837-60837msec

Disk stats (read/write):
  mmcblk0: ios=155/12159, merge=0/0, ticks=680/7601579, in_queue=121793, util=99.83%
read: (g=0): rw=read, bs=(R) 1024KiB-1024KiB, (W) 1024KiB-1024KiB, (T) 1024KiB-1024KiB, ioengine=libaio, iodepth=4
...
fio-3.25
Starting 30 processes
Jobs: 30 (f=30): [R(30)][100.0%][r=155MiB/s][r=154 IOPS][eta 00m:00s]
read: (groupid=0, jobs=30): err= 0: pid=860: Sun Oct  9 10:19:56 2022
  read: IOPS=156, BW=156MiB/s (164MB/s)(9452MiB/60529msec)
    slat (usec): min=156, max=1523.0k, avg=144761.22, stdev=147203.48
    clat (msec): min=14, max=2322, avg=618.77, stdev=273.52
     lat (msec): min=15, max=2386, avg=763.55, stdev=310.75
    clat percentiles (msec):
     |  1.00th=[   48],  5.00th=[  176], 10.00th=[  275], 20.00th=[  397],
     | 30.00th=[  481], 40.00th=[  550], 50.00th=[  617], 60.00th=[  676],
     | 70.00th=[  735], 80.00th=[  810], 90.00th=[  953], 95.00th=[ 1083],
     | 99.00th=[ 1401], 99.50th=[ 1536], 99.90th=[ 1720], 99.95th=[ 1787],
     | 99.99th=[ 2333]
   bw (  KiB/s): min=61142, max=421040, per=100.00%, avg=164219.85, stdev=2321.98, samples=3493
   iops        : min=   30, max=  387, avg=133.55, stdev= 2.28, samples=3493
  lat (msec)   : 20=0.10%, 50=0.96%, 100=1.44%, 250=6.13%, 500=23.43%
  lat (msec)   : 750=39.88%, 1000=20.20%, 2000=7.85%, >=2000=0.02%
  cpu          : usr=0.06%, sys=0.36%, ctx=16656, majf=0, minf=31452
  IO depths    : 1=0.3%, 2=0.6%, 4=99.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=9452,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=4

Run status group 0 (all jobs):
   READ: bw=156MiB/s (164MB/s), 156MiB/s-156MiB/s (164MB/s-164MB/s), io=9452MiB (9911MB), run=60529-60529msec

Disk stats (read/write):
  mmcblk0: ios=18881/0, merge=0/0, ticks=7546318/0, in_queue=120680, util=99.82%
randwrite: (g=0): rw=randwrite, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=4
...
fio-3.25
Starting 30 processes
Jobs: 30 (f=30): [w(30)][100.0%][w=7126KiB/s][w=1781 IOPS][eta 00m:00s]
randwrite: (groupid=0, jobs=30): err= 0: pid=892: Sun Oct  9 10:20:57 2022
  write: IOPS=1720, BW=6883KiB/s (7049kB/s)(404MiB/60072msec); 0 zone resets
    slat (usec): min=15, max=1025, avg=129.03, stdev=48.46
    clat (usec): min=896, max=1361.4k, avg=69502.62, stdev=56803.99
     lat (usec): min=939, max=1361.4k, avg=69637.15, stdev=56802.52
    clat percentiles (msec):
     |  1.00th=[    3],  5.00th=[    6], 10.00th=[   12], 20.00th=[   26],
     | 30.00th=[   42], 40.00th=[   57], 50.00th=[   67], 60.00th=[   78],
     | 70.00th=[   89], 80.00th=[  105], 90.00th=[  123], 95.00th=[  132],
     | 99.00th=[  215], 99.50th=[  326], 99.90th=[  709], 99.95th=[ 1099],
     | 99.99th=[ 1150]
   bw (  KiB/s): min=  415, max= 9403, per=100.00%, avg=6898.21, stdev=39.35, samples=3561
   iops        : min=  103, max= 2336, avg=1710.07, stdev= 9.82, samples=3561
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.98%, 4=2.12%, 10=5.87%, 20=7.82%, 50=18.44%
  lat (msec)   : 100=41.84%, 250=22.14%, 500=0.57%, 750=0.12%, 1000=0.04%
  lat (msec)   : 2000=0.06%
  cpu          : usr=0.68%, sys=1.18%, ctx=114669, majf=0, minf=773
  IO depths    : 1=0.1%, 2=0.1%, 4=99.9%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,103375,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=4

Run status group 0 (all jobs):
  WRITE: bw=6883KiB/s (7049kB/s), 6883KiB/s-6883KiB/s (7049kB/s-7049kB/s), io=404MiB (423MB), run=60072-60072msec

Disk stats (read/write):
  mmcblk0: ios=96/103032, merge=0/57, ticks=167/7151642, in_queue=120600, util=100.00%
randread: (g=0): rw=randread, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=4
...
fio-3.25
Starting 30 processes
Jobs: 30 (f=30): [r(30)][1.5%][r=18.9MiB/s][r=4828 IOPS][eta 01h:07m:04s]
randread: (groupid=0, jobs=30): err= 0: pid=930: Sun Oct  9 10:21:57 2022
  read: IOPS=3980, BW=15.5MiB/s (16.3MB/s)(933MiB/60029msec)
    slat (usec): min=15, max=9387, avg=116.30, stdev=61.23
    clat (usec): min=224, max=495254, avg=29956.20, stdev=22676.95
     lat (usec): min=504, max=495352, avg=30077.89, stdev=22678.65
    clat percentiles (usec):
     |  1.00th=[  1205],  5.00th=[  3261], 10.00th=[  5932], 20.00th=[ 11338],
     | 30.00th=[ 16909], 40.00th=[ 22414], 50.00th=[ 27919], 60.00th=[ 33424],
     | 70.00th=[ 39060], 80.00th=[ 44827], 90.00th=[ 52691], 95.00th=[ 59507],
     | 99.00th=[107480], 99.50th=[152044], 99.90th=[227541], 99.95th=[256902],
     | 99.99th=[354419]
   bw (  KiB/s): min= 4102, max=22786, per=99.93%, avg=15912.00, stdev=95.18, samples=3570
   iops        : min= 1018, max= 5693, avg=3966.45, stdev=23.87, samples=3570
  lat (usec)   : 250=0.01%, 500=0.01%, 750=0.17%, 1000=0.42%
  lat (msec)   : 2=1.97%, 4=3.86%, 10=11.15%, 20=18.15%, 50=51.18%
  lat (msec)   : 100=11.98%, 250=1.05%, 500=0.06%
  cpu          : usr=1.46%, sys=2.56%, ctx=236055, majf=0, minf=795
  IO depths    : 1=0.1%, 2=0.1%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=238971,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=4

Run status group 0 (all jobs):
   READ: bw=15.5MiB/s (16.3MB/s), 15.5MiB/s-15.5MiB/s (16.3MB/s-16.3MB/s), io=933MiB (979MB), run=60029-60029msec

Disk stats (read/write):
  mmcblk0: ios=238781/0, merge=107/0, ticks=7141898/0, in_queue=121786, util=100.00%```

