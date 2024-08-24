
# appvey Command tree:
```
- appvey
  |- Config
  |- project
  |  |- Add
  |  |- build-version
  |  |- DeleteCache
  |  |- delete
  |  |- Deploy
  |  |- env
  |  |- History
  |  |- LastBuild
  |  |- List
  |  |- setting
  |  |- yaml
  |  |- update
  |  |  |- build-number
  |  |  |- env
  |  |  |- Slug
  |  |  |- yaml
  |- build
  |  |- Cancel
  |  |- delete
  |  |- DownloadLog
  |  |- Rerun
  |  |- start
  |  |  |- Commit
  |  |  |- Recent
  |  |  |- Pr

```

```
- testhost : Root command
  |- Config : Configure Appveyor CI token and account
  |- project : Project command
  |  |- Add : Add project
  |  |- build-version : Get project build by version
  |  |- DeleteCache : Delete project build cache
  |  |- delete : Delete project
  |  |- Deploy : Project deployments  subCommand
  |  |- env : Get project environment variables
  |  |- History : Get project history
  |  |- LastBuild : Get project last branch build
  |  |- List : Get projects
  |  |- setting : Get project settings
  |  |- yaml : Get project settings in YAML
  |  |- update : Update with more nested commands...
  |  |  |- build-number : Update project build number
  |  |  |- env : Update project environment variables
  |  |  |- Slug : Update project slug
  |  |  |- yaml : Update project settings in YAML
  |- build : Build with more nested commands...
  |  |- Cancel : Cancel build
  |  |- delete : Delete build
  |  |- DownloadLog : Download build log
  |  |- Rerun : Re-run build
  |  |- start : Start build with more nested commands...
  |  |  |- Commit : Start build of specific branch commit
  |  |  |- Recent : Start build of branch most recent commit
  |  |  |- Pr : Start build of Pull Request


```