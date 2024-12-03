https://github.com/Igalia/webkit-container-sdk

```
Tools/Scripts/build-webkit --wpe --debug --disable-fast-malloc --enable-debug-symbols=full --disable-optimizations -DDEVELOPER_MODE=ON
```

## GDB in wkdev container:

```
WEB_PROCESS_CMD_PREFIX='/usr/bin/gdbserver --no-startup-with-shell localhost:9090' Tools/Scripts/run-minibrowser --debug --wpe

# Another terminal

gdb /app/webkit/WebKitBuild/Release/bin/WebKitWebProcess
handle SIGUSR1 nostop noprint
target remote localhost:9090
```


## Core dumps:
ulimit -c unlimited
sudo service apport start
ls /var/lib/apport/coredump/
 
LD_LIBRARY_PATH=$BUILDDIR/WebKitBuild/JSCOnly/$CONFIG lldb $BUILDDIR/WebKitBuild/JSCOnly/$CONFIG/bin/jsc -c /var/lib/apport/coredump/core._home_justin_WebKit_ReleaseVersion_OpenSource_WebKitBuild_JSCOnly_Release_bin_jsc.1000.3e04bf13-5913-4c49-a98e-cd184262205c.270681.37634874

## Memory debugging

```
MALLOC=0 WEB_PROCESS_CMD_PREFIX=/run/host/bin/heaptrack Tools/Scripts/run-minibrowser --gtk --debug https://stv.prd.sky.ch/show/
/heaptrack --pid 37
```


Also: valgrind:

```
WEBKIT_DEBUG="MemoryPressure" WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 MALLOC=0 WEB_PROCESS_CMD_PREFIX="/usr/bin/valgrind --tool=massif " Tools/Scripts/run-minibrowser --gtk --debug https://stv.prd.sky.ch/show/
```
