I have good news and bad news: The good news is that my VA space changes appear to not regress performance. The bad news is that for some reason, my RPI is so profoundly and dissapointingly slow. I am getting 0.068 as my SP3 score either way
So, I think that means we can go ahead with this plan


On wpe-2.46
```
Tools/Scripts/build-webkit --wpe --release --cross-target=rpi4-64bits-mesa-local --cmakeargs="-DENABLE_MINIBROWSER=ON -DENABLE_WPE_1_1_API=OFF -DCMAKE_BUILD_TYPE=RelWithDebugInfo"
```
clopez
this patch is not correctly shared, it references /home/jmichaud/Development/meta-webkit in Tools/yocto/rpi/bblayers-local.conf which is missing in the shared file.
clopez
[Justin Michaud](https://matrix.to/#/%40jmichaud%3Aigalia.com) BTW, what exactly means "SP3"? Is that JetStream3? (note: I think I asked this question before but I don't see it asked anymore on my Matrix, so sorry if it looks repeated to you)
clopez cambió su nombre a clopez (OoO until 16th)
Justin Michaud
clopez
this patch is not correctly shared, it references /home/jmichaud/Development/meta-webkit in Tools/yocto/rpi/bblayers-local.conf which is missing in the shared file.
It just points to wherever your meta-WebKit checkout is, sorry I missed that
[clopez](https://matrix.to/#/!VdGrDkQDVEGykSkAdo:igalia.com/$9w7IJCd0F6U1OolCtbNvS-k5pPPSRu3GbiZdBaxmdH0?via=igalia.com)
[Justin Michaud](https://matrix.to/#/%40jmichaud%3Aigalia.com) BTW, what exactly means "SP3"? Is that JetStream3? (note: I think I asked this question before but I don't see it asked anymore on my Matrix, so sorry if it looks repeated to you)
Speedometer3
Respondiendo a clopez
Justin Michaud
It just points to wherever your meta-WebKit checkout is, sorry I missed that
And I have the meta WebKit patch too (MW)
This would be easier as branches in one repo, sorry for the mess of patches
clopez
Ok, no worries, I'm OoO until thursday. If you can share by then a complete patch to reproduce your env then I can complete that with measures about raw 32 and 64 bit.
BTW; which webkit base commit are you  using for this?
Justin Michaud
The patch is complete, I just don’t have a way to specify where your personal meta-WebKit checkout is. This is all on 2.46
What kind of speedometer score do you get? It takes like 40 minutes for me, which feels way too slow
lun, 13 abr 2026
clopez
[Justin Michaud](https://matrix.to/#/%40jmichaud%3Aigalia.com): patches to meta-webkit or any other yocto layer should go into Tools/yocto/meta-openembedded_and_meta-webkit.patch
The tool first clones the layers and then applies that patch over all of them (note: you have to add the sources/meta-webkit directory preffix). Example:

```
$ cat Tools/yocto/meta-openembedded_and_meta-webkit.patch|diffstat -p1
 sources/meta-openembedded/meta-gnome/recipes-gnome/libdex/libdex_0.10.1.bb                                                         |   19 +++++++++++++++++++
 sources/meta-openembedded/meta-gnome/recipes-gnome/libpanel/libpanel_1.6.0.bb                                                      |   22 ++++++++++++++++++++++
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof/0001-meson-Check-for-libunwind-instead-of-libunwind-gener.patch |   32 +++++++++++++++++---------------
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof/0001-sysprof-upgrade-48.0-48.1.patch                            |  156 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof/0002-meson-Do-not-invoke-the-commands-to-update-the-icon-.patch |   29 +++++++++++++++++++++++++++++
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof/0003-libsysprof-Check-for-unw_set_caching_policy-before-u.patch |   32 ++++++++++++++++++++++++++++++++
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof/0004-sysprof-greeter-fix-environ-with-shadowing.patch           |   37 +++++++++++++++++++++++++++++++++++++
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof/0005-Make-elf-loader-search-for-debug-links-in-.debug-dir.patch |   47 +++++++++++++++++++++++++++++++++++++++++++++++
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof/0006-build-Adjust-dependency-versions-in-meson-build-conf.patch |   43 +++++++++++++++++++++++++++++++++++++++++++
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof/0007-libsysprof-capture-Disallow-unloading-the-capture-li.patch |   58 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof_3.44.0.bb                                                       |   43 -------------------------------------------
 sources/meta-openembedded/meta-gnome/recipes-gnome/sysprof/sysprof_48.1.bb                                                         |   55 +++++++++++++++++++++++++++++++++++++++++++++++++++++++
 sources/meta-openembedded/meta-webserver/recipes-webadmin/netdata/netdata/netdata.service                                          |    3 +++
 sources/meta-webkit/recipes-browser/images/webkit-dev-ci-tools.bb                                                                  |    1 -
 sources/meta-webkit/recipes-browser/packagegroups/packagegroup-wpewebkit-depends.bb                                                |    3 +++
 sources/meta-webkit/recipes-graphics/hyphen/hyphen_2.8.8.bb                                                                        |   18 ++++++++++++++++++
 sources/poky/meta/recipes-support/icu/icu/ICU-22813_rise_buffer_sizes_pkgdata_PR3058.patch                                         |   70 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 sources/poky/meta/recipes-support/icu/icu_74-2.bb                                                                                  |    1 +
 18 files changed, 610 insertions(+), 59 deletions(-)
```
you can check the speedometer scores from the upstream RPi4 bots here -> https://wpe-perf-dashboard.igalia.com/
[WebKit Performance Dashboard](https://wpe-perf-dashboard.igalia.com/)
wpe-perf-dashboard.igalia.com

the scores the boards get is ~1.28 for 64-bits and for 32-bits it was 1.10 but a month ago it dropped to 0.88 (no idea why, but maybe it would be worth to bisect and check what caused this)
note that the RPi4 bots run with the CPU scheduler performance. Set it also on your board before running the tests:
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

WebKit checkout:

```
diff --git a/Source/WTF/wtf/CompactPtr.h b/Source/WTF/wtf/CompactPtr.h
index c91663a4b6a4..1bc83f6e5377 100644
--- a/Source/WTF/wtf/CompactPtr.h
+++ b/Source/WTF/wtf/CompactPtr.h
@@ -40,13 +40,7 @@
 
 namespace WTF {
 
-#if CPU(ADDRESS64)
-#if CPU(ARM64) && OS(DARWIN) && !PLATFORM(IOS_FAMILY_SIMULATOR)
-#if MACH_VM_MAX_ADDRESS_RAW < (1ULL << 36)
-#define HAVE_36BIT_ADDRESS 1
-#endif
-#endif
-#endif // CPU(ADDRESS64)
+#define HAVE_36BIT_ADDRESS 0
 
 template <typename T>
 class CompactPtr {
diff --git a/Source/bmalloc/libpas/src/libpas/pas_root.c b/Source/bmalloc/libpas/src/libpas/pas_root.c
index 414d16c55ceb..1572f6c2d779 100644
--- a/Source/bmalloc/libpas/src/libpas/pas_root.c
+++ b/Source/bmalloc/libpas/src/libpas/pas_root.c
@@ -396,13 +396,7 @@ pas_root* pas_root_ensure_for_libmalloc_enumeration(void)
 
 #define PAS_SYSTEM_COMPACT_POINTER_SIZE 4
 
-#if PAS_CPU(ADDRESS64)
-#if PAS_ARM64 && PAS_OS(DARWIN) && !PAS_PLATFORM(IOS_FAMILY_SIMULATOR)
-#if MACH_VM_MAX_ADDRESS_RAW < (1ULL << 36)
-#define PAS_HAVE_36BIT_ADDRESS 1
-#endif
-#endif
-#endif // PAS_CPU(ADDRESS64)
+#define PAS_HAVE_36BIT_ADDRESS 0
 
 static inline vm_address_t decode_system_compact_pointer(pas_root* root, uint32_t value)
 {
diff --git a/Tools/yocto/rpi/bblayers-local.conf b/Tools/yocto/rpi/bblayers-local.conf
new file mode 100644
index 000000000000..09fde826e4da
--- /dev/null
+++ b/Tools/yocto/rpi/bblayers-local.conf
@@ -0,0 +1,23 @@
+# POKY_BBLAYERS_CONF_VERSION is increased each time build/conf/bblayers.conf
+# changes incompatibly
+POKY_BBLAYERS_CONF_VERSION = "2"
+
+BBPATH = "${TOPDIR}"
+BBFILES ?= ""
+
+BBLAYERS ?= " \
+  %(BSPDIR)s/sources/poky/meta \
+  %(BSPDIR)s/sources/poky/meta-poky \
+  %(BSPDIR)s/sources/poky/meta-yocto-bsp \
+  %(BSPDIR)s/sources/meta-openembedded/meta-gnome \
+  %(BSPDIR)s/sources/meta-openembedded/meta-multimedia \
+  %(BSPDIR)s/sources/meta-openembedded/meta-networking \
+  %(BSPDIR)s/sources/meta-openembedded/meta-oe \
+  %(BSPDIR)s/sources/meta-openembedded/meta-perl \
+  %(BSPDIR)s/sources/meta-openembedded/meta-python \
+  %(BSPDIR)s/sources/meta-openembedded/meta-webserver \
+  /home/jmichaud/Development/meta-webkit \
+  %(BSPDIR)s/sources/meta-clang \
+  %(BSPDIR)s/sources/meta-browser/meta-chromium \
+  %(BSPDIR)s/sources/meta-raspberrypi \
+  "
diff --git a/Tools/yocto/rpi/manifest.xml b/Tools/yocto/rpi/manifest.xml
index 02566e8e9612..24d789306f11 100644
--- a/Tools/yocto/rpi/manifest.xml
+++ b/Tools/yocto/rpi/manifest.xml
@@ -10,7 +10,7 @@
 
   <project remote="yocto"  revision="6879650b927c96a2464224cdc2bed8245511cbf1" name="poky" path="sources/poky"/>
   <project remote="github" revision="80e01188fa822d87d301ee71973c462d7a865493" name="openembedded/meta-openembedded" path="sources/meta-openembedded"/>
-  <project remote="yocto"  revision="1918a27419dcd5e79954c0dc0edddcde91057a7e" name="meta-raspberrypi" path="sources/meta-raspberrypi"/>
+  <project remote="yocto"  revision="2c646d29912dcc873469a57b1c207e1549c5094d" name="meta-raspberrypi" path="sources/meta-raspberrypi"/>
   <project remote="github" revision="ec00a77f921f2443280f70bb9ca8eef9fe4bc679" name="Igalia/meta-webkit.git" path="sources/meta-webkit"/>
   <project remote="github" revision="df21b1563910c80d7e2964971b7c5b79b5186922" name="kraj/meta-clang.git" path="sources/meta-clang"/>
   <project remote="github" revision="83cb90c618e24af9bc40fb25baab2a0acd47a560" name="OSSystems/meta-browser.git" path="sources/meta-browser"/>
diff --git a/Tools/yocto/targets.conf b/Tools/yocto/targets.conf
index ede39b37badd..8107dcef58c6 100644
--- a/Tools/yocto/targets.conf
+++ b/Tools/yocto/targets.conf
@@ -80,6 +80,15 @@ image_types = tar.xz wic.xz wic.bmap
 patch_file_path = meta-openembedded_and_meta-webkit.patch
 environment[BUILD_WEBKIT_ARGS] = --no-fatal-warnings --cmakeargs="-DENABLE_WPE_QT_API=OFF -DENABLE_DOCUMENTATION=OFF -DENABLE_INTROSPECTION=OFF -DBWRAP_EXECUTABLE=/usr/bin/bwrap -DDBUS_PROXY_EXECUTABLE=/usr/bin/xdg-dbus-proxy"
 
+[rpi4-64bits-mesa-local]
+repo_manifest_path = rpi/manifest.xml
+conf_bblayers_path = rpi/bblayers-local.conf
+conf_local_path = rpi/local-rpi4-64bits-mesa.conf
+image_basename = webkit-dev-ci-tools
+image_types = tar.xz wic.xz wic.bmap
+patch_file_path = meta-openembedded_and_meta-webkit.patch
+environment[BUILD_WEBKIT_ARGS] = --no-fatal-warnings --cmakeargs="-DENABLE_WPE_QT_API=OFF -DENABLE_DOCUMENTATION=OFF -DENABLE_INTROSPECTION=OFF -DBWRAP_EXECUTABLE=/usr/bin/bwrap -DDBUS_PROXY_EXECUTABLE=/usr/bin/xdg-dbus-proxy"
+
 [qemu-riscv64]
 repo_manifest_path = riscv/manifest.xml
 conf_bblayers_path = riscv/bblayers.conf
```

Meta-webkit checkout (referenced above):

```
diff --git a/conf/distro/webkitdevci.conf b/conf/distro/webkitdevci.conf
index 1f952c2..d97888f 100644
--- a/conf/distro/webkitdevci.conf
+++ b/conf/distro/webkitdevci.conf
@@ -50,3 +50,5 @@ PACKAGECONFIG:remove:pn-php = "mysql"
 
 # Whitelist license from some deps.
 LICENSE_FLAGS_ACCEPTED:append = " commercial synaptics-killswitch"
+
+PREFERRED_VERSION_linux-raspberrypi = "6.12.%"
\ No newline at end of file
diff --git a/recipes-devtools/ruby/ruby-json_1.8.6.bb b/recipes-devtools/ruby/ruby-json_1.8.6.bb
index 2571f14..87c25d9 100644
--- a/recipes-devtools/ruby/ruby-json_1.8.6.bb
+++ b/recipes-devtools/ruby/ruby-json_1.8.6.bb
@@ -21,6 +21,6 @@ SRCREV = "7f4cfd853f2c919d854fb95548a19980feff17e8"
 
 RUBY_GEM_NAME = "json"
 RUBY_BUILD_GEMS = "${RUBY_GEM_NAME}.gemspec"
-RUBY_INSTALL_GEMS ?= "${RUBY_GEM_NAME}-${PV}.gem"
+RUBY_INSTALL_GEMS = "${RUBY_GEM_NAME}-${PV}.gem"
 
 BBCLASSEXTEND = "native"
diff --git a/recipes-kernel/linux/linux-raspberrypi/36bit.cfg b/recipes-kernel/linux/linux-raspberrypi/36bit.cfg
new file mode 100644
index 0000000..0c46094
--- /dev/null
+++ b/recipes-kernel/linux/linux-raspberrypi/36bit.cfg
@@ -0,0 +1,4 @@
+CONFIG_ARCH_MMAP_RND_BITS_MIN=16
+CONFIG_ARCH_MMAP_RND_BITS_MAX=19
+CONFIG_ARCH_MMAP_RND_COMPAT_BITS_MIN=9
+CONFIG_ARCH_FORCE_MAX_ORDER=11
diff --git a/recipes-kernel/linux/linux-raspberrypi/4k36bit.patch b/recipes-kernel/linux/linux-raspberrypi/4k36bit.patch
new file mode 100644
index 0000000..a13196b
--- /dev/null
+++ b/recipes-kernel/linux/linux-raspberrypi/4k36bit.patch
@@ -0,0 +1,17 @@
+diff --git a/arch/arm64/include/asm/processor.h b/arch/arm64/include/asm/processor.h
+index 1438424f0064..42a76e156f24 100644
+--- a/arch/arm64/include/asm/processor.h
++++ b/arch/arm64/include/asm/processor.h
+@@ -50,9 +50,9 @@
+  * TASK_UNMAPPED_BASE - the lower boundary of the mmap VM area.
+  */
+ 
+-#define DEFAULT_MAP_WINDOW_64	(UL(1) << VA_BITS_MIN)
+-#define TASK_SIZE_64		(UL(1) << vabits_actual)
+-#define TASK_SIZE_MAX		(UL(1) << VA_BITS)
++#define DEFAULT_MAP_WINDOW_64	(UL(1) << 36)
++#define TASK_SIZE_64		(UL(1) << 36)
++#define TASK_SIZE_MAX		(UL(1) << 36)
+ 
+ #ifdef CONFIG_COMPAT
+ #if defined(CONFIG_ARM64_64K_PAGES) && defined(CONFIG_KUSER_HELPERS)
diff --git a/recipes-kernel/linux/linux-raspberrypi_%.bbappend b/recipes-kernel/linux/linux-raspberrypi_%.bbappend
new file mode 100644
index 0000000..35802fe
--- /dev/null
+++ b/recipes-kernel/linux/linux-raspberrypi_%.bbappend
@@ -0,0 +1,4 @@
+FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
+
+SRC_URI += "file://36bit.cfg"
+SRC_URI += "file://4k36bit.patch"
diff --git a/recipes-kernel/lttng/lttng-modules/0001-src-Kbuild-change-missing-CONFIG_TRACEPOINTS-to-warn.patch b/recipes-kernel/lttng/lttng-modules/0001-src-Kbuild-change-missing-CONFIG_TRACEPOINTS-to-warn.patch
new file mode 100644
index 0000000..120528b
--- /dev/null
+++ b/recipes-kernel/lttng/lttng-modules/0001-src-Kbuild-change-missing-CONFIG_TRACEPOINTS-to-warn.patch
@@ -0,0 +1,46 @@
+From 878f89b6136ff7b870a19e04901cc6f316bbe10a Mon Sep 17 00:00:00 2001
+From: Bruce Ashfield <bruce.ashfield@gmail.com>
+Date: Sat, 15 May 2021 10:26:38 -0400
+Subject: [PATCH] src/Kbuild: change missing CONFIG_TRACEPOINTS to warning
+
+Taken from a previous patch to the main lttng-modules Makefile, by
+Otavio Salvador:
+
+  The lttng-modules are being pulled by the tools-profile image feature,
+  however, not every kernel has the CONFIG_TRACEPOINTS feature enabled.
+
+  This change makes the build do not fail when CONFIG_TRACEPOINTS is not
+  available, allowing it to be kept being pulled by default.
+
+Upstream-Status: Inappropriate [embedded specific]
+
+Signed-off-by: Bruce Ashfield <bruce.ashfield@gmail.com>
+---
+ src/Kbuild | 7 ++++++-
+ 1 file changed, 6 insertions(+), 1 deletion(-)
+
+Index: lttng-modules-2.13.10/src/Kbuild
+===================================================================
+--- lttng-modules-2.13.10.orig/src/Kbuild
++++ lttng-modules-2.13.10/src/Kbuild
+@@ -2,10 +2,13 @@
+ 
+ ifdef CONFIG_LOCALVERSION	# Check if dot-config is included.
+   ifeq ($(CONFIG_TRACEPOINTS),)
+-    $(error The option CONFIG_TRACEPOINTS needs to be enabled in your kernel configuration)
++    $(warning The option CONFIG_TRACEPOINTS needs to be enabled in your kernel configuration)
++    DISABLE_MODULE = y
+   endif # CONFIG_TRACEPOINTS
+ endif # ifdef CONFIG_LOCALVERSION
+ 
++ifneq ($(DISABLE_MODULE),y)
++
+ TOP_LTTNG_MODULES_DIR := $(shell dirname $(lastword $(MAKEFILE_LIST)))/..
+ 
+ lttng_check_linux_version = $(shell pwd)/include/linux/version.h
+@@ -150,3 +153,5 @@ lttng-statedump-objs := lttng-statedump-
+ obj-$(CONFIG_LTTNG) += probes/
+ obj-$(CONFIG_LTTNG) += lib/
+ obj-$(CONFIG_LTTNG) += tests/
++
++endif # DISABLE_MODULE
diff --git a/recipes-kernel/lttng/lttng-modules_2.13.%.bbappend b/recipes-kernel/lttng/lttng-modules_2.13.%.bbappend
new file mode 100644
index 0000000..2360c02
--- /dev/null
+++ b/recipes-kernel/lttng/lttng-modules_2.13.%.bbappend
@@ -0,0 +1,15 @@
+FILESEXTRAPATHS:prepend := "${THISDIR}/lttng-modules:"
+
+# Upgrade to 2.13.16 which includes fixes for kernel 6.12 (uprobe API changes)
+# and already contains all the patches that were applied to 2.13.12.
+PV = "2.13.16"
+
+SRC_URI = "https://lttng.org/files/${BPN}/${BPN}-${PV}.tar.bz2"
+# The Kbuild patch is added by the original recipe's SRC_URI:append
+
+SRC_URI[sha256sum] = "6694414a3701fcd6e05b3cb20cfecae3b46b3dfb9e5361b344851c1f8052e854"
+
+# LICENSE file changed in 2.13.16
+LIC_FILES_CHKSUM = "file://LICENSE;md5=8d0d9f08888046474772a5d745d89d6a"
+
+SRCREV:class-devupstream = "c2743efb222ff2f9f2bb2c85849708c5f5ca8669"
```
