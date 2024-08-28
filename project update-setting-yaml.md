## Update project settings in YAML

### Usage:
  Appvey project update yaml <yaml-setting> [options]

### Arguments:
  <yaml-setting>  YAML file that contain project settings [required]

### Options:
-  -s, --slug           Project slug [required]
  
- [Common options for all commands](common)  


### Example
```
# Assume auto login
Appvey project  update yaml  -s my_appvey  path/to/update.yaml
```

**sample of update.yaml file**

```
version: 1.0.{build}
build:
  project: MySolution.sln
  verbosity: minimal
  publish_wap: true
  ...
```
**Note:**

The different ways to enter token/account, read [How to login](<How to login>)

