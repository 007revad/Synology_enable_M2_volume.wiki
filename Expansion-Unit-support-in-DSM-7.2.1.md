https://www.reddit.com/r/synology/comments/186s6h8/comment/kbaue3c/

### Geminilake: DS1520+, DS920+ and DS720+

| File              | RX418 | DX517 | RX415 | DX513 | DX213 | Comment |
|-------------------|-------|-------|-------|-------|-------|---------|
| model.dtb         | no    | yes   | no    | no    | no    | Fixable |
| synoinfo.conf     | yes   | yes   | no    | no    | no    | Fixable |
| scemd             | yes   | yes   | no    | no    | no    |   ???   |
| scemd.xml         | yes   | yes   | yes   | yes   | yes   | OK      |
| libhwcontrol.so.1 | yes   | yes   | yes   | yes   | yes   | OK      |
| diskaction.xml    | no    | no    | no    | yes   | yes   | OK      |

File locations

```
/etc.defaults/model.dtb
/etc.defaults/synoinfo.conf
/usr/syno/bin/scemd
/usr/syno/etc.defaults/scemd.xml
/usr/lib/libhwcontrol.so.1
/var.defaults/lib/diskaction/diskaction.xml
```

All Synology NAS models have the required drive database files

<br>
