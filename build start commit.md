
## Start build of specific branch commit

### Usage:
  Appvey build start commit \<commit-id> [options]

### Arguments:
  \<commit-id>  Commit Id of specific branch [required]

**Options:**
-  -s, --slug           Project slug [required]
-  -b, --branch         Repository branch [required]
-  --browse             Browse to the build page [default: False]

- [Common options for all commands](common)  


### Example

```ps
Appvey build start commit --slug cloudbuilder a1b2c3e4 

```


### See also

- [build start recent](<build start recent>) 
- [How to login](<How to login>)
- [project history](<project history>)
- [project last-build](<project last-build>)

