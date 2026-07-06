Tested: System76 thelio astra, nvidia proprietary drivers (FOSS doesn't work), debian, gnome, wayland:
```
Debian 6.12.73-1 (2026-02-17) aarch64
```

Required modifying /lib/udev/rules.d/61-gdm.rules and /etc/gdm3/daemon.conf, plus boot CMDLINE to turn on wayland. Check out instructions for that separately, hopefully that will be fixed.

WebKit container sdk (the last working armv7 image):
```
podman image tag ghcr.io/igalia/wkdev-sdk:24.04_arm32 ghcr.io/igalia/wkdev-sdk:2.38-v0-0000000
wkdev-create --name wkdev32 --create-home --home "/home/jmichaud/Development/32" --arch arm --no-pull --version 2.38-v0-0000000
```

Profile (software rendering):

```
jmichaud@wkdev32:~$ cat ~/.profile 
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
export QT_QPA_PLATFORM=xcb
export LIBGL_ALWAYS_SOFTWARE=1
export QT_XCB_FORCE_SOFTWARE_OPENGL=1

```

Instructions:

```
git checkout wpe-2.38
rm -rf /home/jmichaud/Development/ReleaseVersion/OpenSource/Tools/Scripts/libraries
rm -rf WebKitBuild
git checkout .
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.11 python3.11-venv python3.11-dev
cd $HOME && python3.11 -m venv myenv && source myenv/bin/activate
source init-release
export PKG_CONFIG_PATH=$PWD/WebKitBuild/Release:$PKG_CONFIG_PATH

clear; CC=clang CXX=clang++ linux32 Tools/Scripts/build-webkit --wpe --release --no-fatal-warnings --cmakeargs="-DCMAKE_CXX_FLAGS_RELWITHDEBINFO='-O2 -DNDEBUG' -DCMAKE_C_FLAGS_RELWITHDEBINFO='-O2 -DNDEBUG' -DENABLE_API_TESTS=OFF -DENABLE_INTROSPECTION=OFF -DENABLE_WPE_PLATFORM=ON -DENABLE_WPE_1_1_API=OFF -DENABLE_ACCELERATED_2D_CANVAS=OFF -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only -march=armv7-a -mthumb -mfpu=neon -mfloat-abi=hard' -DCMAKE_C_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only -march=armv7-a -mthumb -mfpu=neon -mfloat-abi=hard' -DUSE_LD_LLD=OFF" --no-unified-builds

Tools/Scripts/run-minibrowser --wpe -- --platform=wl https://youtube.com
```

# Youtube 10-foot

```
--- a/Source/WebCore/platform/glib/UserAgentGLib.cpp
+++ b/Source/WebCore/platform/glib/UserAgentGLib.cpp
@@ -78,38 +78,7 @@ static const String platformVersionForUAString()
 static String buildUserAgentString(const UserAgentQuirks& quirks)
 {
     StringBuilder uaString;
-    uaString.append("Mozilla/5.0 (");
-
-    if (quirks.contains(UserAgentQuirks::NeedsMacintoshPlatform))
-        uaString.append(UserAgentQuirks::stringForQuirk(UserAgentQuirks::NeedsMacintoshPlatform));
-    else {
-        uaString.append(platformForUAString(), "; ");
-#if defined(USER_AGENT_BRANDING)
-        uaString.append(USER_AGENT_BRANDING "; ");
-#endif
-        uaString.append(platformVersionForUAString());
-    }
-
-    if (quirks.contains(UserAgentQuirks::NeedsFirefoxBrowser)) {
-        uaString.append(UserAgentQuirks::stringForQuirk(UserAgentQuirks::NeedsFirefoxBrowser));
-        return uaString.toString();
-    }
-
-    uaString.append(") AppleWebKit/605.1.15 (KHTML, like Gecko) ");
-
-    // Note that Chrome UAs advertise *both* Chrome/X and Safari/X, but it does
-    // not advertise Version/X.
-    if (quirks.contains(UserAgentQuirks::NeedsChromeBrowser)) {
-        uaString.append(UserAgentQuirks::stringForQuirk(UserAgentQuirks::NeedsChromeBrowser), ' ');
-    // Version/X is mandatory *before* Safari/X to be a valid Safari UA. See
-    // https://bugs.webkit.org/show_bug.cgi?id=133403 for details.
-    } else
-        uaString.append("Version/16.0 ");
-
-    if (chassisType() == WTF::ChassisType::Mobile)
-        uaString.append("Mobile ");
-    uaString.append("Safari/605.1.15");
-
+    uaString.append("Mozilla/5.0 (Linux; Android 12) Cobalt/22.2.3-gold (PS4)");
     return uaString.toString();
 }
```

```

Tools/Scripts/run-minibrowser --wpe -- --platform=wl https://youtube.com/tv
```