# Windows build fixes (x86):
```
Build with 
wkdev-enter --quiet --no-tty --no-interactive --exec -- bash -lc 'cd /home/jmichaud/Development/DebugVersion/OpenSource && ./Tools/Scripts/build-webkit --win'

Run JSC with:
wkdev-enter --quiet --no-tty --no-interactive --exec -- bash -lc 'cd /home/jmichaud/Development/DebugVersion/OpenSource && WINEDEBUG=-all WINEPATH=WebKitBuild/Release/vcpkg_installed/x64-windows-webkit/bin/ wine WebKitBuild/Release/bin/jsc.exe -e "print(\"hi\")" 2>&1; echo "exit=$?"' 2>&1 | tail -15

fix the build errors, then make sure it runs correctly
```

# Perf testinng 2.38 vs 2.46

```
/jsc-jetstream-compare

Run these benchmarks inside the 32-bit arm container: wkdev-enter --name wkdev32 for an interactive session, or wkdev-enter --name wkdev32 --exec -- $CMD for a batch run.

Use the JS3 cli runner and the JSCOnly builds that are already sitting at:

wpe-2.38 /home/jmichaud/Development/DebugVersion/OpenSource/WebKitBuild/Release/bin/jsc
wpe-2.46 /home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/JSCOnly/Release/bin/jsc

2.38 useDFGJIT=0 useConcurrentJIT=0 is the baseline.

All paths are in-container paths. /home/jmichaud/Development in the container is /home/jmichaud/Development/32/Development outside the container.

Test matrix:

Test useDFGJIT=1 useConcurrentJIT=1 vs useConcurrentJIT=0 useDFGJIT=0 vs vs useConcurrentJIT=0 useDFGJIT=1

Start by giving me statistically signigifant results for hash-map and crypto. You can run subtests by passing them to cli.js.
```

