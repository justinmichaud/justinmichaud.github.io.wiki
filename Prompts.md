# Windows build fixes (x86):

Build with 
wkdev-enter --quiet --no-tty --no-interactive --exec -- bash -lc 'cd /home/jmichaud/Development/DebugVersion/OpenSource && ./Tools/Scripts/build-webkit --win'

Run JSC with:
wkdev-enter --quiet --no-tty --no-interactive --exec -- bash -lc 'cd /home/jmichaud/Development/DebugVersion/OpenSource && WINEDEBUG=-all WINEPATH=WebKitBuild/Release/vcpkg_installed/x64-windows-webkit/bin/ wine WebKitBuild/Release/bin/jsc.exe -e "print(\"hi\")" 2>&1; echo "exit=$?"' 2>&1 | tail -15

fix the build errors, then make sure it runs correctly

# EWS

