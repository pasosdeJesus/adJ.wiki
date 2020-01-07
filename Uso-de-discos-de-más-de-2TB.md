Aunque el programa `fdisk` de OpenBSD tiene una limitación para manejar discos de más de 2TB, es posible usarlos porque paradojicamente el programa `disklabel` si puede operarlos como se explica a continuación.


El siguiente ejemplo emplea un disco externo de 4TB para copias de respaldo, reconocido como `sd0`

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

2. Con `disklabel` cambie el área usada por OpenBSD y cree particiones. En el ejemplo siguiente se creará una sola.
```
