## Report summary

```
[df] [<=>]bpug mcinHAX .
```

First column:

| Character | Description |
| --------- | ----------- |
| d         | Directory   |
| f         | File        |

Second column:

| Character | Description                        |
| --------- | ---------------------------------- |
| <         | Current size is smaller than in DB |
| =         | Sizes match                        |
| >         | Current size is greater than in DB |
| b         | Bcount                             |
| p         | Perm                               |
| u         | Uid                                |
| g         | Gid                                |

Third column:

| Character | Description       |
| --------- | ----------------- |
| m         | Mtime             |
| c         | Ctime             |
| i         | Inode             |
| n         | Linkcount         |
| H         | Hash (files only) |
| A         | ACL               |
| X         | XAttrs            |

For other meanings see `attributes.c`.
