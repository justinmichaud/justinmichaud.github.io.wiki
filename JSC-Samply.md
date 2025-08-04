```
$ cat ~/.profile                     
export LIBGL_ALWAYS_SOFTWARE=1
export QT_XCB_FORCE_SOFTWARE_OPENGL=1

cd ~/Development/ReleaseVersion/OpenSource/WebKitBuild/ && ninja -j 60 && cd ..

TERM=vt100 clear; WEBKIT2_PAUSE_WEB_PROCESS_ON_LAUNCH=0 JSC_useFTLJIT=0 JSC_jitDumpDirectory=/tmp JSC_useSharedArrayBuffer=1 JSC_useJITDump=1 JSC_useTextMarkers=1 JSC_exposeProfilersOnGlobalObject=1 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 linux32 ~/Development/samply/target/release/samply record -- WebKitBuild/bin/MiniBrowser http://localhost:8080


TERM=vt100 clear; WEBKIT2_PAUSE_WEB_PROCESS_ON_LAUNCH=0 JSC_useFTLJIT=0 JSC_jitDumpDirectory=/tmp JSC_useSharedArrayBuffer=1 JSC_useJITDump=1 JSC_useTextMarkers=1 JSC_exposeProfilersOnGlobalObject=1 WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 ~/Development/samply/target/release/samply record -- WebKitBuild/bin/MiniBrowser http://justinmichaud.com/8bitbench
```