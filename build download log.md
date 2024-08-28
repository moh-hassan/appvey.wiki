
## log: Download build log

### Usage:
  Appvey build download log [options]

### Options:
  - -s, --slug           Slug name [required]
  - -j, --job-id         Build JobId
  - -b, --version  Build version. Both job-id and build-version are mutually exclusive.
 
- [Common options for all commands](common)  

**NOTE**
>Only --version or --Job-id are allowed. 


### Example

```ps
Appvey build download log --slug cloudbuilder  --version 1.2.3

Appvey build download log --slug cloudbuilder  --build-id 123456

```

### See also:
 [How to login](<How to login>)
 
