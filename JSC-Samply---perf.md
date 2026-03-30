# JSC CLI samply (macOS)

```
samply % cargo build --release
./Tools/Scripts/build-jsc --release
DYLD_FRAMEWORK_PATH=WebKitBuild/Release ~/Development/samply/target/release/samply record WebKitBuild/Release/jsc --useJITDump=1 --useTextMarkers=1 --exposeProfilersOnGlobalObject=1 --jitDumpDirectory=/tmp --jitPolicyScale=0.001 --useConcurrentJIT=0 JSTests/microbenchmarks/date-to-locale-string.js
```

# Linux (container sdk)
```
rustup upgrade
rustup toolchain uninstall stable && rustup toolchain install stable
rustup default stable
git clone git@github.com:mstange/samply.git
cargo build --release

./Tools/Scripts/build-webkit --release --jsc-only --export-compile-commands --cmakeargs="-DCMAKE_BUILD_TYPE=RelWithDebugInfo"
~/Development/samply/target/release/samply record -- WebKitBuild/JSCOnly/Release/bin/jsc --useJITDump=1 --exposeProfilersOnGlobalObject=1 --jitDumpDirectory=/tmp/ --jitPolicyScale=0.001 --useConcurrentJIT=0 JSTests/microbenchmarks/date-to-locale-string.js
```

# WPE

```
$ cat ~/.profile                     
export LIBGL_ALWAYS_SOFTWARE=1
export QT_XCB_FORCE_SOFTWARE_OPENGL=1

rm compile_commands.json; rm ../compile_commands.json; rm -rf WebKitBuild; rm -rf ../WebKitBuild; git clean -fd
mkdir WebKitBuild; cd WebKitBuild

# 32-bit
CC=clang-18 CXX=clang++-18 linux32 cmake -DPORT=GTK -DCMAKE_BUILD_TYPE=Release -GNinja -DDEVELOPER_MODE=ON -DDEVELOPER_MODE_FATAL_WARNINGS=OFF -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -mthumb -march=armv7-a+fp -fno-omit-frame-pointer -gline-tables-only' -DCMAKE_C_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -mthumb -march=armv7-a+fp -fno-omit-frame-pointer -gline-tables-only' -DUSE_LD_LLD=OFF -DFORCE_32BIT=ON -DCMAKE_PREFIX_PATH="/usr" -DCMAKE_LIBRARY_ARCHITECTURE=armv7-a+fp ..

# 64-bit
CC=clang-18 CXX=clang++-18 cmake -DPORT=GTK -DCMAKE_BUILD_TYPE=Release -GNinja -DDEVELOPER_MODE=ON -DDEVELOPER_MODE_FATAL_WARNINGS=OFF -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only' -DCMAKE_C_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only' -DUSE_LD_LLD=OFF ..


cd ~/Development/ReleaseVersion/OpenSource/WebKitBuild/ && ninja -j 60 && cd ..

# 32-bit
TERM=vt100 clear; JSC_useConcurrentGC=0 JSC_useFTLJIT=0 JSC_jitDumpDirectory=/tmp JSC_useSharedArrayBuffer=1 JSC_useJITDump=1 JSC_useTextMarkers=1 JSC_exposeProfilersOnGlobalObject=1 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 JSC_validateOptions=1 linux32 ~/Development/samply/target/release/samply record --presymbolicate --browsers -- WebKitBuild/bin/MiniBrowser http://localhost:8080

# 64-bit
TERM=vt100 clear; JSC_useConcurrentGC=0 JSC_useFTLJIT=0 JSC_jitDumpDirectory=/tmp JSC_useSharedArrayBuffer=1 JSC_useJITDump=1 JSC_useTextMarkers=1 JSC_exposeProfilersOnGlobalObject=1 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 JSC_validateOptions=1 ~/Development/samply/target/release/samply record --presymbolicate --browsers -- WebKitBuild/bin/MiniBrowser http://localhost:8080

# Test
TERM=vt100 clear; WEBKIT2_PAUSE_WEB_PROCESS_ON_LAUNCH=0 JSC_useFTLJIT=0 JSC_jitDumpDirectory=/tmp JSC_useSharedArrayBuffer=1 JSC_useJITDump=1 JSC_useTextMarkers=1 JSC_exposeProfilersOnGlobalObject=1 JSC_validateOptions=1 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 ~/Development/samply/target/release/samply record --presymbolicate --browsers -- WebKitBuild/bin/MiniBrowser http://justinmichaud.com/8bitbench
```

# JSC profiler

```
rm /tmp/JSCSampilingProfile-*; TERM=vt100 clear; JSC_useFTLJIT=0 JSC_useSharedArrayBuffer=1 JSC_exposeProfilersOnGlobalObject=1 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 JSC_useSamplingProfiler=1 JSC_validateOptions=1 JSC_samplingProfilerPath=/tmp/ WebKitBuild/bin/MiniBrowser http://localhost:8080

TERM=vt100 ./Tools/Scripts/display-profiler-output /tmp/JSCSampilingProfile...
```

# JSC bytecode profiler

```
rm JSCProfile* JSCSampilingProfile-*; TERM=vt100 clear; JSC_useFTLJIT=0 JSC_useSharedArrayBuffer=1 JSC_exposeProfilersOnGlobalObject=1 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 JSC_useSamplingProfiler=1 JSC_validateOptions=1 JSC_useProfiler=1 JSC_dumpProfilerDataAtExit=1 JSC_abbreviateSourceCodeForProfiler=1 WebKitBuild/bin/MiniBrowser http://localhost:8080

TERM=vt100 ./Tools/Scripts/display-profiler-output JSCProfile...

# or

echo "s" | ./Tools/Scripts/display-profiler-output JSCProfile-... | more

for file in ./JSCProfile-*.json; do echo "d" | ./Tools/Scripts/display-profiler-output "$file" > "${file}-summary.txt"; done
```

# Running microbenchmarks

```
run-jsc-benchmarks --benchmarks="for-of-vs-for-each" --microbenchmarks TipOfTree:WebKitBuildToT/Release/jsc Patched:WebKitBuild/Release/jsc
```
