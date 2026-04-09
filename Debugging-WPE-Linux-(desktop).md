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

-- OR --
sudo bash -c 'echo "/tmp/core_files/core.%e.%p.%h.%t" > /proc/sys/kernel/core_pattern'
sudo mkdir -p /tmp/core_files
cat /proc/sys/kernel/core_pattern
 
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

### Debugging offlineasm

```

cd /home/jmichaud/Development/DebugVersion/OpenSource/WebKitBuild/JSCOnly/Debug/ && /usr/bin/clang++-19 -E -DBUILDING_JSCONLY__ -DBUILDING_WEBKIT=1 -DBUILDING_WITH_CMAKE=1 -DHAVE_CONFIG_H=1 -DPAS_BMALLOC=1 -D_GLIBCXX_ASSERTIONS=1 -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/WebKitBuild/JSCOnly/Debug/JavaScriptCore/Headers -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/WebKitBuild/JSCOnly/Debug -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/API -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/assembler -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/b3 -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/b3/air -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/bindings -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/builtins -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/bytecode -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/bytecompiler -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/dfg -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/disassembler -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/disassembler/ARM64 -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/disassembler/zydis/Zydis -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/domjit -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/ftl -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/fuzzilli -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/heap -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/debugger -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/inspector -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/inspector/agents -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/inspector/augmentable -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/inspector/remote -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/interpreter -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/jit -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/llint -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/parser -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/profiler -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/runtime -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/tools -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/wasm -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/wasm/js -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/yarr -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/WebKitBuild/JSCOnly/Debug/JavaScriptCore/DerivedSources -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/WebKitBuild/JSCOnly/Debug/JavaScriptCore/DerivedSources/inspector -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/WebKitBuild/JSCOnly/Debug/JavaScriptCore/DerivedSources/runtime -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/WebKitBuild/JSCOnly/Debug/JavaScriptCore/DerivedSources/yarr -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/WebKitBuild/JSCOnly/Debug/WTF/Headers -I/home/jmichaud/Development/64/Development/DebugVersion/OpenSource/WebKitBuild/JSCOnly/Debug/bmalloc/Headers -fno-omit-frame-pointer -fno-optimize-sibling-calls -fdiagnostics-color=always -fcolor-diagnostics -Wextra -Wall -Werror=undefined-internal -Werror=undefined-inline -pipe -Wno-noexcept-type -Wno-psabi -Wno-misleading-indentation -Wno-parentheses-equality -Qunused-arguments -Wundef -Wpointer-arith -Wmissing-format-attribute -Wformat-security -Wcast-align -Wno-tautological-compare -fasynchronous-unwind-tables -fdebug-types-section -fno-strict-aliasing -fno-exceptions -fno-rtti -fcoroutines -fsanitize=address  -ffunction-sections -fdata-sections -g -std=c++23 -fPIC -fvisibility=hidden -fvisibility-inlines-hidden -MD -MT Source/JavaScriptCore/CMakeFiles/LowLevelInterpreterLib.dir/llint/LowLevelInterpreter.cpp.o -MF Source/JavaScriptCore/CMakeFiles/LowLevelInterpreterLib.dir/llint/LowLevelInterpreter.cpp.o.d -o Source/JavaScriptCore/CMakeFiles/LowLevelInterpreterLib.dir/llint/LowLevelInterpreter.cpp.o -c /home/jmichaud/Development/64/Development/DebugVersion/OpenSource/Source/JavaScriptCore/llint/LowLevelInterpreter.cpp
```

# Debug unit test

```
lldb
b Threading.cpp:518
process handle SIGUSR1 -n false -p true -s false
process attach --name WebKitWebProcess --waitfor

run-webkit-tests --show-window --no-timeout --no-retry /path/to/tests
```

# Using rr

```
objdump -d WebKitBuild/JSCOnly/Debug/bin/jsc | grep -i 'strex' | wc -l
```

# Dump class layout
```
nm -gDC WebKitBuild/GTK/Release/lib/libwebkitgtk-6.0.so | grep Style

```

# Mac minibrowser lldb

```
__XPC_WEBKIT2_PAUSE_WEB_PROCESS_ON_LAUNCH=1 __XPC_JSC_useJIT=0 JSC_useJIT=0 DYLD_FRAMEWORK_PATH=/Users/justinmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/Release/ WebKitBuild/Release/MiniBrowser.app/Contents/MacOS/MiniBrowser https://example.com
lldb -p $(ps -ef | awk '$8=="/Users/justinmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/Release/com.apple.WebKit.WebContent.xpc/Contents/MacOS/com.apple.WebKit.WebContent.Development" {print $2}' | tail -n +2)
```

Turn on child process debuggability

Remember to check Console for sandbox violations

# Linux lldb layout test
```
WEBKIT_PAUSE_WEB_PROCESS_ON_LAUNCH=1 run-webkit-tests fast/workers/dedicated-worker-lifecycle.html --no-timeout --debug
lldb -n WebKitWebProcess --wait-for
```

# Heap breakdown

```
brew install moreutils watch
```

#mac
Compile with #define BENABLE_MALLOC_HEAP_BREAKDOWN / ENABLE_MALLOC_HEAP_BREAKDOWN

#linux
-DENABLE_MALLOC_HEAP_BREAKDOWN=on

```
# linux
JSC_jitMemoryReservationSize=0 Tools/Scripts/run-minibrowser --release 'http://127.0.0.1:8080' |& grep --line-buffered Assembler |  ts '[%Y-%m-%d %H:%M:%S]'

# mac
JSC_jitMemoryReservationSize=0 Tools/Scripts/run-minibrowser --release 'http://127.0.0.1:8080'

javascript:$vm.gc()
notifyutil -p org.WebKit.lowMemory

while :; do vmmap $(ps -ef | awk '$8=="/Users/justinmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/Release/com.apple.WebKit.WebContent.xpc/Contents/MacOS/com.apple.WebKit.WebContent.Development" {print $2}') |& grep --line-buffered Assembler |  ts '[%Y-%m-%d %H:%M:%S]'; sleep 5; done
```

System malloc + instruments:
```
clear; build-webkit --release --export-compile-commands --system-malloc --enable-debug-symbols=full

MallocStackLogging=1 DYLD_FRAMEWORK_PATH=/Users/justinmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/Release/ Malloc=1 __XPC_Malloc=1 JSC_jitMemoryReservationSize=0 __XPC_JSC_jitMemoryReservationSize=0 JSC_validateOptions=1 xcrun xctrace record --template Allocations --output trace.trace --launch -- WebKitBuild/Release/MiniBrowser.app/Contents/MacOS/MiniBrowser 'http://127.0.0.1:8080'
```


# Memory sampling macos

```
diff --git a/Source/WebKit/UIProcess/WebProcessPool.cpp b/Source/WebKit/UIProcess/WebProcessPool.cpp
index 46a8b1a0df62..3e3927de9113 100644
--- a/Source/WebKit/UIProcess/WebProcessPool.cpp
+++ b/Source/WebKit/UIProcess/WebProcessPool.cpp
@@ -1110,6 +1110,7 @@ void WebProcessPool::initializeNewWebProcess(WebProcessProxy& process, WebsiteDa
 
     registerDisplayConfigurationCallback();
     registerHighDynamicRangeChangeCallback();
+    startMemorySampler(120);
 }
 
 void WebProcessPool::prewarmProcess()

clear; build-webkit --release --export-compile-commands --enable-debug-symbols=full --memory-sampler

JSC_useJIT=0 __XPC_JSC_useJIT=0 JSC_validateOptions=1 WEBKIT_SAMPLE_MEMORY=1 Tools/Scripts/run-minibrowser --release 'http://127.0.0.1:8080'


```

# Heaptrack

```
Malloc=1

```

TODO: support MallocStackLogging on linux like Instruments does
