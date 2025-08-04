```
$ cat ~/.profile                     
export LIBGL_ALWAYS_SOFTWARE=1
export QT_XCB_FORCE_SOFTWARE_OPENGL=1

cd ~/Development/ReleaseVersion/OpenSource/WebKitBuild/ && ninja -j 60 && cd ..

# 32-bit
TERM=vt100 clear; JSC_useFTLJIT=0 JSC_jitDumpDirectory=/tmp JSC_useSharedArrayBuffer=1 JSC_useJITDump=1 JSC_useTextMarkers=1 JSC_exposeProfilersOnGlobalObject=1 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 JSC_validateOptions=1 linux32 ~/Development/samply/target/release/samply record --presymbolicate --browsers -- WebKitBuild/bin/MiniBrowser http://localhost:8080

# 64-bit
TERM=vt100 clear; JSC_useFTLJIT=0 JSC_jitDumpDirectory=/tmp JSC_useSharedArrayBuffer=1 JSC_useJITDump=1 JSC_useTextMarkers=1 JSC_exposeProfilersOnGlobalObject=1 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 JSC_validateOptions=1 ~/Development/samply/target/release/samply record --presymbolicate --browsers -- WebKitBuild/bin/MiniBrowser http://localhost:8080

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
