## add: Add project

### Usage:
  Appvey project add <repository-name> [options]

### Arguments:
  \<repository-name>  Repository Name in the form: account/repo [required]

Options:
-  -p, --provider <bitBucket|gitHub|gitLab>  Repository Provider [default: gitHub]
- [Common options for all commands](common)  
 

### Example
```
# Assume auto login

Appvey project add -p github  my_appvey
```

**Note:**

The different ways to enter token/account, read [How to login](<How to login>)
 