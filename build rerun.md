## rerun: Re-run build

### Usage:
  Appvey build rerun <build-id> [options]

### Arguments:
  \<build-id>  BuildId [required]

### Options:  
-  -s, --slug           Optional Slug, need to browse build page
-  -i, --incomplete     False (default value) for full build re-run. Set it to True to rerun only failed or cancelled jobs in multi jobs build. [default: False]

- [Common options for all commands](common)  

### Example
```ps
Appvey build rerun 123456
```

### See also

[How to login](<How to login>)

 