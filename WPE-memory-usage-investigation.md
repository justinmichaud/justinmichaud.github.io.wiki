WPE 2.52, built using WKDev container sdk

I have instructions / patches below, but I am working off: https://github.com/WebKit/WebKit/compare/webkitglib/2.52...justinmichaud:WebKit:testing/252-memory?expand=1

# Disable prewarming (only one WPEProcess)
```
diff --git a/Source/WTF/Scripts/Preferences/UnifiedWebPreferences.yaml b/Source/WTF/Scripts/Preferences/UnifiedWebPreferences.yaml
index bd8f04d169a7..e815cff7ce13 100644
--- a/Source/WTF/Scripts/Preferences/UnifiedWebPreferences.yaml
+++ b/Source/WTF/Scripts/Preferences/UnifiedWebPreferences.yaml
@@ -7241,7 +7241,7 @@ ServiceWorkersEnabled:
     WebKitLegacy:
       default: false
     WebKit:
-      default: true
+      default: false
     WebCore:
       default: false
   sharedPreferenceForWebProcess: true
diff --git a/Source/WebKit/UIProcess/API/APIProcessPoolConfiguration.h b/Source/WebKit/UIProcess/API/APIProcessPoolConfiguration.h
index dd33c11b3422..c76f9c85fad3 100644
--- a/Source/WebKit/UIProcess/API/APIProcessPoolConfiguration.h
+++ b/Source/WebKit/UIProcess/API/APIProcessPoolConfiguration.h
@@ -120,6 +120,7 @@ public:
 
     bool processSwapsOnNavigation() const
     {
+        return false;
         return m_processSwapsOnNavigationFromClient.value_or(m_processSwapsOnNavigationFromExperimentalFeatures);
     }
     void setProcessSwapsOnNavigation(bool swaps) { m_processSwapsOnNavigationFromClient = swaps; }
diff --git a/Source/WebKit/UIProcess/WebProcessPool.cpp b/Source/WebKit/UIProcess/WebProcessPool.cpp
index 411dbdbf1195..fb4d5b494979 100644
--- a/Source/WebKit/UIProcess/WebProcessPool.cpp
+++ b/Source/WebKit/UIProcess/WebProcessPool.cpp
@@ -1117,6 +1117,8 @@ void WebProcessPool::initializeNewWebProcess(WebProcessProxy& process, WebsiteDa
 
 void WebProcessPool::prewarmProcess()
 {
+    return;
+
     if (m_prewarmedProcesses.computeSize() >= prewarmedProcessCountLimit())
         return;
```

# Heaptrack (system malloc)
```
git checkout webkitglib/2.52

cd ~/Development/ReleaseVersion/OpenSource

cat << HERE > patch
diff --git a/Source/WebKit/UIProcess/linux/MemoryPressureMonitor.cpp b/Source/WebKit/UIProcess/linux/MemoryPressureMonitor.cpp
index 0742705a66f3..f4a5350d9a11 100644
--- a/Source/WebKit/UIProcess/linux/MemoryPressureMonitor.cpp
+++ b/Source/WebKit/UIProcess/linux/MemoryPressureMonitor.cpp
@@ -284,6 +284,9 @@ static int systemMemoryUsedAsPercentage(FILE* memInfoFile, FILE* zoneInfoFile, C
     if (memoryAvailable > memoryTotal)
         return -1;
 
+if (memoryAvailable > 300 * MB)
+        memoryAvailable = 300 * MB;
+
     int memoryUsagePercentage = ((memoryTotal - memoryAvailable) * 100) / memoryTotal;
     LOG(MemoryPressure, "MemoryPressureMonitor::memory: real (total: %zu kB) (available: %zu kB) (usage: %d%%)", memoryTotal, memoryAvailable, memoryUsagePercentage);
     if (memoryController->isActive()) {
HERE

git apply patch
rm patch

CC=clang CXX=clang++ Tools/Scripts/build-webkit --gtk --release --cmakeargs="-DCMAKE_BUILD_TYPE=RelWithDebInfo -DENABLE_MINIBROWSER=ON -DENABLE_WPE_QT_API=OFF -DENABLE_THUNDER=OFF -DUSE_LIBBACKTRACE=OFF -DENABLE_WEB_RTC=ON -DENABLE_DEVELOPER_MODE=ON -DDEBUG_FISSION=OFF -DCMAKE_C_FLAGS='-fno-omit-frame-pointer -mno-omit-leaf-frame-pointer -fno-optimize-sibling-calls' -DCMAKE_CXX_FLAGS='-fno-omit-frame-pointer -mno-omit-leaf-frame-pointer -fno-optimize-sibling-calls'" --export-compile-commands --system-malloc --makeargs=-j10

sudo apt install libboost-dev libboost-iostreams-dev libboost-filesystem-dev libboost-container-dev libboost-program-options-dev
sudo apt install qtbase5-dev extra-cmake-modules \
  libkf5coreaddons-dev libkf5i18n-dev libkf5itemmodels-dev \
  libkf5threadweaver-dev libkf5configwidgets-dev libkf5kio-dev \
  libkf5iconthemes-dev libkchart-dev

# debug symbols for system libraries
sudo apt-get install -y ubuntu-dbgsym-keyring
. /etc/os-release
printf 'deb http://ddebs.ubuntu.com %s main restricted universe multiverse\n\
deb http://ddebs.ubuntu.com %s-updates main restricted universe multiverse\n' \
  "$VERSION_CODENAME" "$VERSION_CODENAME" | sudo tee /etc/apt/sources.list.d/ddebs.list
sudo apt-get update

sudo apt install \
  libc6-dbg \
  libstdc++6-dbgsym \
  libglib2.0-0t64-dbgsym \
  libgstreamer1.0-0-dbgsym libgstreamer-plugins-base1.0-0-dbgsym \
  libgstreamer-plugins-bad1.0-0-dbgsym libgstreamer-plugins-good1.0-0-dbgsym \
  libnice10-dbgsym libsoup-3.0-0-dbgsym \
  libgnutls30t64-dbgsym libgcrypt20-dbgsym libssl3t64-dbgsym \
  libgbm1-dbgsym libdrm2-dbgsym libegl-mesa0-dbgsym \
  libfreetype6-dbgsym libfontconfig1-dbgsym libcairo2-dbgsym \
  libharfbuzz0b-dbgsym libicu74-dbgsym mesa-libgallium-dbgsym

git clone git@github.com:KDE/heaptrack.git
cd heaptrack
git checkout v1.5.0
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j10
sudo make install

WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 JSC_validateOptions=1 MALLOC=0 JSC_useSharedArrayBuffer=0 JSC_jitMemoryReservationSize=0 HEAPTRACK_ENABLE_DEBUGINFOD=1 JSC_useDollarVM=1 WEB_PROCESS_CMD_PREFIX=/usr/local/bin/heaptrack Tools/Scripts/run-minibrowser --gtk --release "https://luna.amazon.ca/game/hollow-knight/B0DXR2BGQT?isLGTV=true&g=s"

# in the url bar
javascript: $vm.gc() | $vm.triggerMemoryPressure()

```

# Yusuke's tool (with libpas)

```
CC=clang CXX=clang++ Tools/Scripts/build-webkit --gtk --release --cmakeargs="-DCMAKE_BUILD_TYPE=RelWithDebInfo -DENABLE_MINIBROWSER=ON -DENABLE_WPE_QT_API=OFF -DENABLE_THUNDER=OFF -DUSE_LIBBACKTRACE=OFF -DENABLE_WEB_RTC=ON -DENABLE_DEVELOPER_MODE=ON -DDEBUG_FISSION=OFF -DCMAKE_C_FLAGS='-fno-omit-frame-pointer -mno-omit-leaf-frame-pointer -fno-optimize-sibling-calls' -DCMAKE_CXX_FLAGS='-fno-omit-frame-pointer -mno-omit-leaf-frame-pointer -fno-optimize-sibling-calls'" --export-compile-commands --makeargs=-j10
```

https://github.com/Constellation/WebKit/tree/pleiades/Tools/pleiades

```
# or https://github.com/justinmichaud/WebKit/tree/pleiades which has my changes
git clone git@github.com:Constellation/WebKit.git Constellation
cd Constellation/
git checkout pleiades
cd Tools/pleiades
make build

rm -rf /tmp/pleiades*; WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 LD_PRELOAD=~/Development/Constellation/Tools/pleiades/target/release/libpleiades_hook.so MallocStackLogging=1 JSC_jitDumpDirectory=/tmp JSC_textMarkersDirectory=/tmp JSC_useJITDump=1 JSC_useTextMarkers=1 JSC_exposeProfilersOnGlobalObject=1 JSC_maxNumWasmFastMemories=0 JSC_useWasmFastMemory=0 JSC_useSourceProviderCache=0 JSC_useCodeCache=0 JSC_forceMiniVMMode=1 JSC_useDollarVM=1 Tools/Scripts/run-minibrowser --gtk --release "https://luna.amazon.ca/game/hollow-knight/B0DXR2BGQT?isLGTV=true&g=s"

# in the url bar
javascript: $vm.gc() | $vm.triggerMemoryPressure()

~/Development/Constellation/Tools/pleiades/target/release/pleiades-cli --log-path /tmp/pleiades-alloc.WebKitWebProcess.*.bin export -o /tmp/profile.json
samply load /tmp/profile.json

```