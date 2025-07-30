```
$ cat ~/.profile                     
export LIBGL_ALWAYS_SOFTWARE=1
export QT_XCB_FORCE_SOFTWARE_OPENGL=1


JSC_useJITDump=1 JSC_useTextMarkers=1 JSC_exposeProfilersOnGlobalObject=1 JSC_useFTLJIT=0 linux32 ~/Development/samply/target/release/samply record -- bin/MiniBrowser http://localhost:8080
```