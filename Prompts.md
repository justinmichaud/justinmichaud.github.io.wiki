# Windows build fixes (x86):
```
Build with 
wkdev-enter --quiet --no-tty --no-interactive --exec -- bash -lc 'cd /home/jmichaud/Development/DebugVersion/OpenSource && ./Tools/Scripts/build-webkit --win'

Run JSC with:
wkdev-enter --quiet --no-tty --no-interactive --exec -- bash -lc 'cd /home/jmichaud/Development/DebugVersion/OpenSource && WINEDEBUG=-all WINEPATH=WebKitBuild/Release/vcpkg_installed/x64-windows-webkit/bin/ wine WebKitBuild/Release/bin/jsc.exe -e "print(\"hi\")" 2>&1; echo "exit=$?"' 2>&1 | tail -15

fix the build errors, then make sure it runs correctly
```

# Perf testinng 2.38 vs 2.46

````
/jsc-jetstream-compare 

We are running JSC inside the 32-bit arm container: wkdev-enter --name wkdev32 for an interactive session, or wkdev-enter --name wkdev32 --exec -- $CMD for a batch run.

wpe-2.46 /home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/JSCOnly/Release/bin/jsc

wpe-2.38 /home/jmichaud/Development/DebugVersion/OpenSource/WebKitBuild/Release/bin/jsc

All paths are in-container paths. /home/jmichaud/Development in the container is /home/jmichaud/Development/32/Development outside the container.

If you need to build wpe-2.46, go inside the container and use:
``` 
cd $HOME && python3.11 -m venv myenv && source myenv/bin/activate
export PKG_CONFIG_PATH=$PWD/WebKitBuild/Release:$PKG_CONFIG_PATH
cd ~/Development/ReleaseVersion/OpenSource/
CC=clang CXX=clang++ linux32 Tools/Scripts/build-webkit --jsc-only --release --no-fatal-warnings --cmakeargs="-DENABLE_INTROSPECTION=OFF -DENABLE_ACCELERATED_2D_CANVAS=OFF -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only -march=armv7-a -mthumb -mfpu=neon -mfloat-abi=hard' -DCMAKE_C_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only -march=armv7-a -mthumb -mfpu=neon -mfloat-abi=hard' -DUSE_LD_LLD=OFF" --no-unified-builds
``` 


If you need to build wpe-2.38, go inside the container and use:
``` 
cd $HOME && python3.11 -m venv myenv && source myenv/bin/activate
export PKG_CONFIG_PATH=$PWD/WebKitBuild/Release:$PKG_CONFIG_PATH
cd ~/Development/DebugVersion/OpenSource/
CC=clang CXX=clang++ linux32 Tools/Scripts/build-webkit --jsc-only --release --no-fatal-warnings --cmakeargs="-DENABLE_INTROSPECTION=OFF -DENABLE_ACCELERATED_2D_CANVAS=OFF -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only -march=armv7-a -mthumb -mfpu=neon -mfloat-abi=hard' -DCMAKE_C_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only -march=armv7-a -mthumb -mfpu=neon -mfloat-abi=hard' -DUSE_LD_LLD=OFF" --no-unified-builds
``` 

You should test the CLI version of JS3, without any wasm subtests. Your methodology should be identical to run-benchmark.

Baseline: wpe-2.38
Patched: wpe-2.46

Stop when results become statistically significant.
````

