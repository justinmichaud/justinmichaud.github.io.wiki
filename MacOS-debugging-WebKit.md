Remember to open your xcode projects and change the locations to prevent build products from multiple checkouts from contaminating each other. This can cause your build to silently fall back to system webkit.

Also remember to disable SIP.

<img width="780" height="598" alt="Screenshot 2026-03-23 at 8 30 17 PM" src="https://github.com/user-attachments/assets/10949674-2aab-40d6-9e0c-0ce8de77b35d" />
<img width="780" height="598" alt="Screenshot 2026-03-23 at 8 30 26 PM" src="https://github.com/user-attachments/assets/00bfda25-5c39-4c5a-b257-af1a1e9eba57" />



```
clear; build-webkit --debug --export-compile-commands
build-webkit --release --export-compile-commands --enable-debug-symbols=full
generate-compile-commands WebKitBuild/Debug


run-webkit-tests --debug --no-build compositing/checkerboard.html --no-timeout
/usr/bin/lldb -n  com.apple.WebKit.WebContent.Development
```