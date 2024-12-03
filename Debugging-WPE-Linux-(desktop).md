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
```
ulimit -c unlimited
sudo service apport start
ls /var/lib/apport/coredump/
 
LD_LIBRARY_PATH=$BUILDDIR/WebKitBuild/JSCOnly/$CONFIG lldb $BUILDDIR/WebKitBuild/JSCOnly/$CONFIG/bin/jsc -c /var/lib/apport/coredump/core._home_justin_WebKit_ReleaseVersion_OpenSource_WebKitBuild_JSCOnly_Release_bin_jsc.1000.3e04bf13-5913-4c49-a98e-cd184262205c.270681.37634874
```

## Memory debugging

```
MALLOC=0 WEB_PROCESS_CMD_PREFIX=/run/host/bin/heaptrack Tools/Scripts/run-minibrowser --gtk --debug https://stv.prd.sky.ch/show/
/heaptrack --pid 37
```


Also: valgrind:

```
WEBKIT_DEBUG="MemoryPressure" WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 MALLOC=0 WEB_PROCESS_CMD_PREFIX="/usr/bin/valgrind --tool=massif " Tools/Scripts/run-minibrowser --gtk --debug https://stv.prd.sky.ch/show/
```

Strong ref tracker:
```
JSC_validateOptions=1 JSC_useDollarVM=1 JSC_enableStrongRefTracker=1 JSC_dumpHeapOnLowMemory=0 JSC_useSourceProviderCache=0 JSC_useCodeCache=0 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 Tools/Scripts/run-minibrowser --debug --gtk https://stv.prd.sky.ch/show/

# In the url bar:
javascript: $vm.gc() | $vm.triggerMemoryPressure()

```

## Run a test case in gdb until it crashes
```
export BUILDDIR=/home/igalia/jmichaud/WebKit; export VM=$BUILDDIR/WebKitBuild/JSCOnly/Release/; LD_LIBRARY_PATH=$VM gdb -ex="handle SIGUSR1 nostop noprint" -ex="r" --args $VM/bin/jsc --validateOptions=1 js-api/export-arity.js -m --collectContinuously=1 --forceICFailure=1 --useWebAssemblyFastMemory=0

Until crash:
for i in {1..10}; do export BUILDDIR=/home/igalia/jmichaud/WebKit; export VM=$BUILDDIR/WebKitBuild/JSCOnly/Release/; LD_LIBRARY_PATH=$VM gdb -ex="handle SIGUSR1 nostop noprint" -ex="set pagination off" -ex="run" -ex="quit" --args $VM/bin/jsc --validateOptions=1 js-api/export-arity.js -m --collectContinuously=1 --forceICFailure=1 --useWebAssemblyFastMemory=0; done

jobs -l
kill [pid]
```

```
cd ../../; ./Tools/Scripts/build-jsc --jsc-only --export-compile-commands --release --cmakeargs="-DCMAKE_C_FLAGS='-g2' -DCMAKE_CXX_FLAGS='-g2'"; cd JSTests/wasm

for i in {1..1 }; do export BUILDDIR=/home/igalia/jmichaud/WebKit; export VM=$BUILDDIR/WebKitBuild/JSCOnly/Release/; LD_LIBRARY_PATH=$VM gdb -ex="handle SIGUSR1 nostop noprint" -ex="set pagination off" -ex="run" -ex="quit" --args $VM/bin/jsc --validateOptions=1 js-api/export-arity.js -m --collectContinuously=1 --forceICFailure=1 --useWebAssemblyFastMemory=0 --useWasmLLIntLoopOSR=0 --useWasmLLIntEpilogueOSR=0 --useWasmLLIntPrologueOSR=1 --numberOfDFGCompilerThreads=1 --numberOfWasmCompilerThreads=1 --jitAllowList=doCall --dumpDisassembly=0 --useDFGJIT=0 --useConcurrentJIT=1 --thresholdForBBQOptimizeAfterWarmUp=1 --thresholdForBBQOptimizeSoon=1 --jitMemoryReservationSize=2085760 ; done

while export BUILDDIR=/home/igalia/jmichaud/WebKit && export VM=$BUILDDIR/WebKitBuild/JSCOnly/Release/ && LD_LIBRARY_PATH=$VM $VM/bin/jsc --validateOptions=1 stress/bbq-concurrent-call-armv7.js -m --collectContinuously=1 --forceICFailure=1 --useWebAssemblyFastMemory=0 --useWasmLLIntLoopOSR=0 --useWasmLLIntEpilogueOSR=0 --useWasmLLIntPrologueOSR=1 --numberOfDFGCompilerThreads=1 --numberOfWasmCompilerThreads=1 --jitAllowList=doCall --dumpDisassembly=0 --useDFGJIT=0 --useConcurrentJIT=1 --thresholdForBBQOptimizeAfterWarmUp=1 --thresholdForBBQOptimizeSoon=1 --jitMemoryReservationSize=2085760 2>~/out.txt; do echo "-"; done

pro hand -p false -s false SIGUSR1
```

### Build with LTO

```

ln -sf $VM/compile_commands.json compile_commands.json
rm -rf WebKitBuild/{WPE,GTK,JSCOnly}
CXX=clang++ CC=clang CFLAGS=-flto CXXFLAGS=-flto LDFLAGS=-flto Tools/Scripts/build-webkit --wpe --release --export-compile-commands --fuse-ld=lld
export BUILDDIR=/home/justin/WebKit/DebugVersion/OpenSource/; export VM=$BUILDDIR/WebKitBuild/WPE/Release/; LD_LIBRARY_PATH=$VM $VM/bin/jsc --validateOptions=1

```
