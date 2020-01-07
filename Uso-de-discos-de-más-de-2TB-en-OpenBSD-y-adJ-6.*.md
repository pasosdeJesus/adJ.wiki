Aunque el programa `fdisk` de OpenBSD tiene una limitación para manejar discos de más de 2TB, es posible usarlos porque paradojicamente el programa `disklabel` si puede operarlos como se explica a continuación.


El siguiente ejemplo emplea un disco externo de 4TB para copias de respaldo, reconocido como `sd0`, se ha ejecutado en un adJ 6.5 pero el procedimiento análogo se había realizado en versiones anteriores.

```sh
$ dmesg | grep sd0
sd0 at scsibus5 targ 1 lun 0: <Seagate, BUP Portable, 0004> SCSI4 0/direct fixed serial.0bc2ac260000NAB9MSQQ
sd0: 3815447MB, 512 bytes/sector, 7814037167 sectors
```

1. Si se requiere inicialice el disco a la máxima capacidad que `fdisk`  reconoce con `doas fdisk -iy sd0`

```sh
$ doas fdisk -iy sd0         
Writing MBR at offset 0.
$ doas fdisk /dev/rsd0c
Disk: /dev/rsd0c        geometry: 32960/511/255 [4294852800 Sectors]
Offset: 0       Signature: 0xAA55
            Starting         Ending         LBA Info:
 #: id      C   H   S -      C   H   S [       start:        size ]
-------------------------------------------------------------------------------
 0: 00      0   0   0 -      0   0   0 [           0:           0 ] unused      
 1: 00      0   0   0 -      0   0   0 [           0:           0 ] unused      
 2: 00      0   0   0 -      0   0   0 [           0:           0 ] unused      
*3: A6      0   1   2 -  32959 510 255 [         256:  4294852544 ] OpenBSD     
```

2. Con `disklabel` cambie el área usada por OpenBSD para usar todo el disco (con `*`) y cree particiones. En el ejemplo siguiente se creará una sola.
```
$ doas disklabel -E /dev/rsd0c
Label editor (enter '?' for help at any prompt)
/dev/rsd0c> p
OpenBSD area: 256-4294852800; size: 4294852544; free: 4294852544
#                size           offset  fstype [fsize bsize   cpg]
  c:       7814037167                0  unused                    
/dev/rsd0c> ?
Available commands:
 ? | h    - show help                 n [part] - set mount point
 A        - auto partition all space  p [unit] - print partitions
 a [part] - add partition             q        - quit & save changes
 b        - set OpenBSD boundaries    R [part] - resize auto allocated partition
 c [part] - change partition size     r        - display free space
 D        - reset label to default    s [path] - save label to file
 d [part] - delete partition          U        - undo all changes
 e        - edit drive parameters     u        - undo last change
 g [d|u]  - [d]isk or [u]ser geometry w        - write label to disk
 i        - modify disklabel UID      X        - toggle expert mode
 l [unit] - print disk label header   x        - exit & lose changes
 M        - disklabel(8) man page     z        - delete all partitions
 m [part] - modify partition

Suffixes can be used to indicate units other than sectors:
 'b' (bytes), 'k' (kilobytes), 'm' (megabytes), 'g' (gigabytes) 't' (terabytes)
 'c' (cylinders), '%' (% of total disk), '&' (% of free space).
Values in non-sector units are truncated to the nearest cylinder boundary.
/dev/rsd0c> b
Starting sector: [256] 
Size ('*' for entire disk): [4294852544] *
/dev/rsd0c> a a
offset: [256] 
size: [7814036911] 
FS type: [4.2BSD] 
/dev/rsd0c> p
OpenBSD area: 256-7814037167; size: 7814036911; free: 47
#                size           offset  fstype [fsize bsize   cpg]
  a:       7814036864              256  4.2BSD   8192 65536     1 
  c:       7814037167                0  unused                    
/dev/rsd0c> w
/dev/rsd0c> q
```

3. Inicialice la partición creada para usarla con OpenBSD/adJ:
```
doas newfs /dev/rsd0a
```

4. Monte la partición 
```
$ doas mount /dev/sd0a /mnt/usb
$ df -h
Filesystem     Size    Used   Avail Capacity  Mounted on
...
/dev/sd0a      3.6T    8.0K    3.4T     0%    /mnt/usb
```

5. Use su disco escribiendo en `/mnt/usb`