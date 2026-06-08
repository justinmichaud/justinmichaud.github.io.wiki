WPE 2.52, built using WKDev container sdk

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

clear; CC=clang CXX=clang++ Tools/Scripts/build-webkit --gtk --release --cmakeargs="-DENABLE_MINIBROWSER=ON -DENABLE_WPE_QT_API=OFF -DENABLE_THUNDER=OFF -DUSE_LIBBACKTRACE=OFF -DENABLE_WEB_RTC=ON -DENABLE_DEVELOPER_MODE=ON" --export-compile-commands --system-malloc --enable-debug-symbols=full --makeargs=-j10

MALLOC=0 JSC_useSharedArrayBuffer=0 JSC_jitMemoryReservationSize=0 WEB_PROCESS_CMD_PREFIX=/run/host/bin/heaptrack Tools/Scripts/run-minibrowser --gtk --release https://luna.amazon.ca/game/hollow-knight/B0DXR2BGQT?isLGTV=true&g=s


```