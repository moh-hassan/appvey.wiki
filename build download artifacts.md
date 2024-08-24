
## artifacts: Download build artifacts of last build or by a version in the project

### Usage:
  Appvey build download artifacts [options]

### Options:
-  -s, --slug           Slug name [required]
-  -b, --branch         Repository branch
-  -j, --job-id         Build JobId
-  --build-version      Build version. Both job-id and version are mutually exclusive, either JobId or Version must be specified
-  -l, --location       Directory where to save artifacts, relative or absolute path [default: .]
-  --list               Show artifacts without download [default: False]
-  -f, --filter         Filter artifacts using wildcard symbols
  
- [Common options for all commands](common)  