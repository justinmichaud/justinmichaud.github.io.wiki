Remember to open your xcode projects and change the locations to prevent build products from multiple checkouts from contaminating each other

```
clear; build-webkit --debug --export-compile-commands
build-webkit --release --export-compile-commands --enable-debug-symbols=full
generate-compile-commands WebKitBuild/Debug


run-webkit-tests --debug --no-build compositing/checkerboard.html --no-timeout
/usr/bin/lldb -n  com.apple.WebKit.WebContent.Development
```