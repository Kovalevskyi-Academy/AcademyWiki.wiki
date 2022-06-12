## test

`test key -w0 -d4 -i1 -e -db -v` - run test containers

`test -h` - show help of usage


* `key` - course key **_(required)_** (jcb, jdd, ...)  // **required**
* `-w`,`--week=<week>` - week number // **required**
* `-d`,`--day=<day>` - day number // **required**
* `-i`,`--id=<id>` - container id  // **optional**
* `-e`,`--error` - show only errors  // **optional**
* `-db`,`--debug` - show std out/error prints and time of each test  // **optional**
* `-v`,`--verbose` - show extra long error messages  // **optional**
* `-h`,`--help` - show help