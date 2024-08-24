Appvey 1.0.0-beta5+df9460c

appvey v1.0.0-beta5+df9460c
Copyright (c) 2024 Mohamed Hassan

log: Download build log

Usage:
  Appvey build download log [options]

Options:
  -s, --slug           Slug name [required]
  -j, --job-id         Build JobId
  -b, --build-version  Build version. Both job-id and build-version are mutually exclusive.
  -v, --verbose        Verbose http connection. [default: False]
  -t, --token          Appveyor token v2. Type dash '-' to enter/paste token from keyboard or @filename to read token from filename or skip it to read token from environment var.
  -a, --account        Appveyor User account or skip it to read account from environment var.
  -p, --proxy-address  Proxy server should be in the form http://proxy:port
  --proxy-user         Proxy user/password should be in the form username:password
  --save               File to save output response.
  -o, --output         File to save screen output.
  -?, -h, --help       Show help and usage information

