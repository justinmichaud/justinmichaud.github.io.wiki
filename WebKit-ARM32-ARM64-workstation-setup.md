# Intro

Opinionated guide to setting up Fedora Silverblue with clangd and vscodium/zed, for WebKit development, as quickly and repeatably as possible.

I use gnome and swing interchangeably 

Tested:
- x86_64
- WSL
- Arm64 (System76 Thelio Astra)

### Separate dev partition

I have an luks-encrypted btrfs volume called ~/Development, alongside my main installation. The passphrase is stored on my yubikey, configured to enter the password with a long-press.

I added this partition after setup, just to make everything simple.

This allows me to separate my development checkouts from my host system, as well as to add permission masking if need-be (for Yocto container stuff) in the future.

We make ~/wkdev-home, the container home folder. Inside it, we mount the Development partition.

```
blkid
sudo cryptsetup luksDump /dev/sda4
```

```
$ sudo cat /etc/crypttab
...
# One for each partition, main and development. This uuid matches luksDump.
luks-cb2b40ef-44c2-4bab-94f7-bda5487b9d15 UUID=luks-cb2b40ef-44c2-4bab-94f7-bda5487b9d15 none discard
```

```
sudo cryptsetup luksOpen /dev/sda4 luks-cb2b40ef-44c2-4bab-94f7-bda5487b9d15
sudo blkid # This uuid (for the /dev/mapper/luks-luks-cb2b40ef-44c2-4bab-94f7-bda5487b9d15) is what you use for fstab
```

```
$ cat /etc/fstab
...
#
# /etc/fstab
# Created by anaconda on Thu Jan  2 19:41:11 2025
#
# Accessible filesystems, by reference, are maintained under '/dev/disk/'.
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info.
#
# After editing this file, run 'systemctl daemon-reload' to update systemd
# units generated from this file.
#
UUID=dde61cfe-192d-416c-a72f-e8854f653b30   /                                           btrfs   subvol=root,compress=zstd:1,x-systemd.device-timeout=0   0 0 
UUID=f70979e4-ed32-4a61-baea-3cc82e301cb8   /boot                                       ext4    defaults                                                 1 2 
UUID=9763-FC29                              /boot/efi                                   vfat    umask=0077,shortname=winnt                               0 2 
UUID=dde61cfe-192d-416c-a72f-e8854f653b30   /var                                        btrfs   subvol=var,compress=zstd:1,x-systemd.device-timeout=0    0 0 
UUID=dde61cfe-192d-416c-a72f-e8854f653b30   /home                                       btrfs   subvol=home,compress=zstd:1,x-systemd.device-timeout=0   0 0 

UUID=0c41c49d-a0b8-4413-bb33-176c1c6e28b0   /var/home/jmichaud/wkdev-home/Development   btrfs   nofail,x-systemd.device-timeout=0                                                   0 0 
```

```
sudo systemctl daemon-reload
sudo mount -a -v # ensure everything is working

# Fixes SELinux relabeling warnings
sudo restorecon -Rv /var/home/jmichaud/wkdev-home/Development > /dev/null
sudo umount /var/home/jmichaud/wkdev-home/Development 
sudo mount -a -v

reboot
```


### Troubleshooting fstab
I messed up the SELinux labels when modifying the fstab entries, and needed to do the following to fix them. Note that this is a pretty dangerous command for silverblue.
```
sudo restorecon -Rv /etc
```

### Running other architectures via QEMU (i.e: armv7, arm64, riscv64)

```
sudo rpm-ostree install qemu-user-static # maybe: qemu qemu-kvm gnome-boxes
systemctl status systemd-binfmt.service
ls /proc/sys/fs/binfmt_misc

# Use the docker.io version
podman run --rm --privileged multiarch/qemu-user-static --reset -p yes

# Test it out
sudo podman run --arch riscv64 -it ubuntu # or arm, arm64
uname -a # Might match host kernel, if not using qemu
getconf LONG_BIT # Should be 32 for arm
ps -uax # Look for pid 1, qemu for qemu, bash for native
```

### Running another arch natively (armv7 on arm64)
In order to build and test the armv7 port, we want to run an armhf container on an arm64 workstation without emulation.
TODO

### Building custom sdk container for another arch

If there isn't already an image for your target platform, you can build one:

``` 
./scripts/host-only/wkdev-sdk-bakery --name wkdev-sdk --mode build --arch arm --tag "armtest" --verbose

# > 817a7fbafe7ccbd32f766778bbedb9aa17aa70dcf8feeb6f17ea45d47810a257

podman image tag 817a7fbafe7ccbd32f766778bbedb9aa17aa70dcf8feeb6f17ea45d47810a257 jmichaud/wkdev-sdk:armtest

# Debug issues:
# See "STEP X ... 73761c3b5d9" before failure, run:
podman run --pids-limit -1 -it 73761c3b5d9 /bin/bash
# Then manually follow the Containerfile step that failed.

# Test it
podman images
podman run --arch arm -it localhost/jmichaud/wkdev-sdk:armtest

# Now create the container
WKDEV_SDK_CONTAINER_REGISTRY="localhost" WKDEV_SDK_CONTAINER_REGISTRY_USER_NAME="jmichaud" ./scripts/host-only/wkdev-create --name wkdev32 --create-home --home "/home/jmichaud/wkdev-home-32/" --arch "arm" --tag armtest --verbose
```

### Misc. podman notes

Moving image to/from root or to/from another computer
```
sudo podman push 99d2061646f731a9eb45ce8c4ebc41cdcd72bd573482bb7aec93ac918e470492 dir:/tmp/armtestimg
podman pull dir:/tmp/armtestimg
```

Change container runtime (needed when building from source):
```
sudo tee /etc/containers/containers.conf << HERE
[engine]
runtime="runc"
HERE
sudo systemctl restart podman
```

### AMDGPU kernel patches for Thelio Astra (Ampere Altra ARM64)
The included nvidia gpu did not play nicely with 32-bit containers unless I used software rendering + nouveau, which was unusable.

I installed an AMD Radeon RX 6500 XT 4GB, and then did the following via KVM:

Follow https://docs.fedoraproject.org/en-US/quick-docs/kernel-build-custom/

Tested with 6.13. I added the two patches here (https://github.com/AmpereComputing/linux-ampere-altra-erratum-pcie-65) to my local patch file, and uncommented the .local buildid (as described in the docs).

Then I booted into the new kernel with grub, and my AMD card worked perfectly with wayland.

Grub:
```
sudo vi /etc/default/grub

GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_SAVEDEFAULT=true
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console serial"
GRUB_CMDLINE_LINUX="pcie_aspm=off amdgpu.aspm=0 amdgpu.runpm=0 quiet console=tty1 console=ttyS0,115200 mitigations=off"
GRUB_DISABLE_RECOVERY="true"
GRUB_ENABLE_BLSCFG=true

```

Then:
```
sudo grub2-mkconfig --output=/boot/grub2/grub.cfg
```

```
jmichaud@localhost-live:~/kernel$ cat kernel-local 
CONFIG_ALTRA_ERRATUM_82288=y
# This file is intentionally left empty in the stock kernel. Its a nicety
# added for those wanting to do custom rebuilds with altered config opts.

jmichaud@localhost-live:~/kernel$ cat linux-kernel-test.patch 
diff --git a/arch/arm64/include/asm/exception.h b/arch/arm64/include/asm/exception.h
index d48fc16584cd3..08ff1cfca2c25 100644
--- a/arch/arm64/include/asm/exception.h
+++ b/arch/arm64/include/asm/exception.h
@@ -69,6 +69,7 @@ void do_el0_sys(unsigned long esr, struct pt_regs *regs);
 void do_sp_pc_abort(unsigned long addr, unsigned long esr, struct pt_regs *regs);
 void bad_el0_sync(struct pt_regs *regs, int reason, unsigned long esr);
 void do_el0_cp15(unsigned long esr, struct pt_regs *regs);
+int do_alignment_fixup(unsigned long addr, unsigned int esr, struct pt_regs *regs);
 int do_compat_alignment_fixup(unsigned long addr, struct pt_regs *regs);
 void do_el0_svc(struct pt_regs *regs);
 void do_el0_svc_compat(struct pt_regs *regs);
diff --git a/arch/arm64/kernel/Makefile b/arch/arm64/kernel/Makefile
index 71c29a2a2f190..20c17df03a095 100644
--- a/arch/arm64/kernel/Makefile
+++ b/arch/arm64/kernel/Makefile
@@ -26,7 +26,7 @@ KCOV_INSTRUMENT_entry-common.o := n
 KCOV_INSTRUMENT_idle.o := n
 
 # Object file lists.
-obj-y			:= debug-monitors.o entry.o irq.o fpsimd.o		\
+obj-y			:= alignment.o debug-monitors.o entry.o irq.o fpsimd.o	\
 			   entry-common.o entry-fpsimd.o process.o ptrace.o	\
 			   setup.o signal.o sys.o stacktrace.o time.o traps.o	\
 			   io.o vdso.o hyp-stub.o psci.o cpu_ops.o		\
diff --git a/arch/arm64/kernel/alignment.c b/arch/arm64/kernel/alignment.c
new file mode 100644
index 0000000000000..86d6c62aac5b9
--- /dev/null
+++ b/arch/arm64/kernel/alignment.c
@@ -0,0 +1,1049 @@
+// SPDX-License-Identifier: GPL-2.0-only
+/*
+ * Copyright (C) 2023 Ampere Computing LLC
+ */
+
+#include <linux/init.h>
+#include <linux/io.h>
+#include <linux/perf_event.h>
+#include <linux/printk.h>
+#include <linux/uaccess.h>
+
+#include <asm/exception.h>
+#include <asm/insn.h>
+#include <asm/text-patching.h>
+#include <asm/ptrace.h>
+#include <asm/traps.h>
+
+static __always_inline int __aarch64_insn_is_class_ldst(u32 insn)
+{
+	return (insn & 0x0A000000) == 0x08000000;
+}
+
+static __always_inline int __aarch64_insn_is_dc_zva(u32 insn)
+{
+	return (insn & 0xFFFFFFE0) == 0xD50B7420;
+}
+
+static int copy_from_user_io(void *to, const void __user *from, unsigned long n)
+{
+	const u8 __user *src = from;
+	u8 *dest = to;
+
+	for (; n; n--)
+		if (get_user(*dest++, src++))
+			break;
+	return n;
+}
+
+static int copy_to_user_io(void __user *to, const void *from, unsigned long n)
+{
+	const u8 *src = from;
+	u8 __user *dest = to;
+
+	for (; n; n--)
+		if (put_user(*src++, dest++))
+			break;
+	return n;
+}
+
+static int align_load(unsigned long addr, int sz, u64 *out)
+{
+	union {
+		u8 d8;
+		u16 d16;
+		u32 d32;
+		u64 d64;
+		char c[8];
+	} data;
+
+	if (sz != 1 && sz != 2 && sz != 4 && sz != 8)
+		return 1;
+	if (is_ttbr0_addr(addr)) {
+		if (copy_from_user_io(data.c, (const void __user *)addr, sz))
+			return 1;
+	} else
+		memcpy_fromio(data.c, (const void __iomem *)addr, sz);
+	switch (sz) {
+	case 1:
+		*out = data.d8;
+		break;
+	case 2:
+		*out = data.d16;
+		break;
+	case 4:
+		*out = data.d32;
+		break;
+	case 8:
+		*out = data.d64;
+		break;
+	default:
+		return 1;
+	}
+	return 0;
+}
+
+static int align_store(unsigned long addr, int sz, u64 val)
+{
+	union {
+		u8 d8;
+		u16 d16;
+		u32 d32;
+		u64 d64;
+		char c[8];
+	} data;
+
+	switch (sz) {
+	case 1:
+		data.d8 = val;
+		break;
+	case 2:
+		data.d16 = val;
+		break;
+	case 4:
+		data.d32 = val;
+		break;
+	case 8:
+		data.d64 = val;
+		break;
+	default:
+		return 1;
+	}
+	if (is_ttbr0_addr(addr)) {
+		if (copy_to_user_io((void __user *)addr, data.c, sz))
+			return 1;
+	} else
+		memcpy_toio((void __iomem *)addr, data.c, sz);
+	return 0;
+}
+
+static int align_dc_zva(unsigned long addr, struct pt_regs *regs)
+{
+	int bs = read_cpuid(DCZID_EL0) & 0xf;
+	int sz = 1 << (bs + 2);
+
+	addr &= ~(sz - 1);
+	if (is_ttbr0_addr(addr)) {
+		for (; sz; sz--) {
+			if (align_store(addr, 1, 0))
+				return 1;
+		}
+	} else
+		memset_io((void __iomem *)addr, 0, sz);
+	return 0;
+}
+
+static u64 get_vn_dt(int n, int t)
+{
+	u64 res;
+
+	switch (n) {
+#define V(n)						\
+	case n:						\
+		asm("cbnz %w1, 1f\n\t"			\
+		    "mov %0, v"#n".d[0]\n\t"		\
+		    "b 2f\n\t"				\
+		    "1: mov %0, v"#n".d[1]\n\t"		\
+		    "2:" : "=r" (res) : "r" (t));	\
+		break					\
+
+	V(0);  V(1);  V(2);  V(3);  V(4);  V(5);  V(6);  V(7);
+	V(8);  V(9);  V(10); V(11); V(12); V(13); V(14); V(15);
+	V(16); V(17); V(18); V(19); V(20); V(21); V(22); V(23);
+	V(24); V(25); V(26); V(27); V(28); V(29); V(30); V(31);
+#undef V
+	default:
+		res = 0;
+		break;
+	}
+	return res;
+}
+
+static void set_vn_dt(int n, int t, u64 val)
+{
+	switch (n) {
+#define V(n)						\
+	case n:						\
+		asm("cbnz %w1, 1f\n\t"			\
+		    "mov v"#n".d[0], %0\n\t"		\
+		    "b 2f\n\t"				\
+		    "1: mov v"#n".d[1], %0\n\t"		\
+		    "2:" :: "r" (val), "r" (t));	\
+		break					\
+
+	V(0);  V(1);  V(2);  V(3);  V(4);  V(5);  V(6);  V(7);
+	V(8);  V(9);  V(10); V(11); V(12); V(13); V(14); V(15);
+	V(16); V(17); V(18); V(19); V(20); V(21); V(22); V(23);
+	V(24); V(25); V(26); V(27); V(28); V(29); V(30); V(31);
+#undef Q
+	default:
+		break;
+	}
+}
+
+static u64 replicate64(u64 val, int bits)
+{
+	switch (bits) {
+	case 8:
+		val = (val << 8) | (val & 0xff);
+		fallthrough;
+	case 16:
+		val = (val << 16) | (val & 0xffff);
+		fallthrough;
+	case 32:
+		val = (val << 32) | (val & 0xffffffff);
+		break;
+	default:
+		break;
+	}
+	return val;
+}
+
+static u64 elem_get(u64 hi, u64 lo, int index, int esize)
+{
+	int shift = index * esize;
+	u64 mask = GENMASK(esize - 1, 0);
+
+	if (shift < 64)
+		return (lo >> shift) & mask;
+	else
+		return (hi >> (shift - 64)) & mask;
+}
+
+static void elem_set(u64 *hi, u64 *lo, int index, int esize, u64 val)
+{
+	int shift = index * esize;
+	u64 mask = GENMASK(esize - 1, 0);
+
+	if (shift < 64)
+		*lo = (*lo & ~(mask << shift)) | ((val & mask) << shift);
+	else
+		*hi = (*hi & ~(mask << (shift - 64))) | ((val & mask) << (shift - 64));
+}
+
+static int align_ldst_pair(u32 insn, struct pt_regs *regs)
+{
+	const u32 OPC = GENMASK(31, 30);
+	const u32 L_MASK = BIT(22);
+
+	int opc = FIELD_GET(OPC, insn);
+	int L = FIELD_GET(L_MASK, insn);
+
+	bool wback = !!(insn & BIT(23));
+	bool postindex = !(insn & BIT(24));
+
+	int n = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RN, insn);
+	int t = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT, insn);
+	int t2 = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT2, insn);
+	bool is_store = !L;
+	bool is_signed = !!(opc & 1);
+	int scale = 2 + (opc >> 1);
+	int datasize = 8 << scale;
+	u64 uoffset = aarch64_insn_decode_immediate(AARCH64_INSN_IMM_7, insn);
+	s64 offset = sign_extend64(uoffset, 6) << scale;
+	u64 address;
+	u64 data1, data2;
+	u64 dbytes;
+
+	if ((is_store && (opc & 1)) || opc == 3)
+		return 1;
+
+	if (wback && (t == n || t2 == n) && n != 31)
+		return 1;
+
+	if (!is_store && t == t2)
+		return 1;
+
+	dbytes = datasize / 8;
+
+	address = regs_get_register(regs, n << 3);
+
+	if (!postindex)
+		address += offset;
+
+	if (is_store) {
+		data1 = pt_regs_read_reg(regs, t);
+		data2 = pt_regs_read_reg(regs, t2);
+		if (align_store(address, dbytes, data1) ||
+		    align_store(address + dbytes, dbytes, data2))
+			return 1;
+	} else {
+		if (align_load(address, dbytes, &data1) ||
+		    align_load(address + dbytes, dbytes, &data2))
+			return 1;
+		if (is_signed) {
+			data1 = sign_extend64(data1, datasize - 1);
+			data2 = sign_extend64(data2, datasize - 1);
+		}
+		pt_regs_write_reg(regs, t, data1);
+		pt_regs_write_reg(regs, t2, data2);
+	}
+
+	if (wback) {
+		if (postindex)
+			address += offset;
+		if (n == 31)
+			regs->sp = address;
+		else
+			pt_regs_write_reg(regs, n, address);
+	}
+
+	return 0;
+}
+
+static int align_ldst_pair_simdfp(u32 insn, struct pt_regs *regs)
+{
+	const u32 OPC = GENMASK(31, 30);
+	const u32 L_MASK = BIT(22);
+
+	int opc = FIELD_GET(OPC, insn);
+	int L = FIELD_GET(L_MASK, insn);
+
+	bool wback = !!(insn & BIT(23));
+	bool postindex = !(insn & BIT(24));
+
+	int n = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RN, insn);
+	int t = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT, insn);
+	int t2 = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT2, insn);
+	bool is_store = !L;
+	int scale = 2 + opc;
+	int datasize = 8 << scale;
+	u64 uoffset = aarch64_insn_decode_immediate(AARCH64_INSN_IMM_7, insn);
+	s64 offset = sign_extend64(uoffset, 6) << scale;
+	u64 address;
+	u64 data1_d0, data1_d1, data2_d0, data2_d1;
+	u64 dbytes;
+
+	if (opc == 0x3)
+		return 1;
+
+	if (!is_store && t == t2)
+		return 1;
+
+	dbytes = datasize / 8;
+
+	address = regs_get_register(regs, n << 3);
+
+	if (!postindex)
+		address += offset;
+
+	if (is_store) {
+		data1_d0 = get_vn_dt(t, 0);
+		data2_d0 = get_vn_dt(t2, 0);
+		if (datasize == 128) {
+			data1_d1 = get_vn_dt(t, 1);
+			data2_d1 = get_vn_dt(t2, 1);
+			if (align_store(address, 8, data1_d0) ||
+			    align_store(address + 8, 8, data1_d1) ||
+			    align_store(address + 16, 8, data2_d0) ||
+			    align_store(address + 24, 8, data2_d1))
+				return 1;
+		} else {
+			if (align_store(address, dbytes, data1_d0) ||
+			    align_store(address + dbytes, dbytes, data2_d0))
+				return 1;
+		}
+	} else {
+		if (datasize == 128) {
+			if (align_load(address, 8, &data1_d0) ||
+			    align_load(address + 8, 8, &data1_d1) ||
+			    align_load(address + 16, 8, &data2_d0) ||
+			    align_load(address + 24, 8, &data2_d1))
+				return 1;
+		} else {
+			if (align_load(address, dbytes, &data1_d0) ||
+			    align_load(address + dbytes, dbytes, &data2_d0))
+				return 1;
+			data1_d1 = data2_d1 = 0;
+		}
+		set_vn_dt(t, 0, data1_d0);
+		set_vn_dt(t, 1, data1_d1);
+		set_vn_dt(t2, 0, data2_d0);
+		set_vn_dt(t2, 1, data2_d1);
+	}
+
+	if (wback) {
+		if (postindex)
+			address += offset;
+		if (n == 31)
+			regs->sp = address;
+		else
+			pt_regs_write_reg(regs, n, address);
+	}
+
+	return 0;
+}
+
+static int align_ldst_regoff(u32 insn, struct pt_regs *regs)
+{
+	const u32 SIZE = GENMASK(31, 30);
+	const u32 OPC = GENMASK(23, 22);
+	const u32 OPTION = GENMASK(15, 13);
+	const u32 S = BIT(12);
+
+	u32 size = FIELD_GET(SIZE, insn);
+	u32 opc = FIELD_GET(OPC, insn);
+	u32 option = FIELD_GET(OPTION, insn);
+	u32 s = FIELD_GET(S, insn);
+	int scale = size;
+	int extend_len = (option & 0x1) ? 64 : 32;
+	bool extend_unsigned = !(option & 0x4);
+	int shift = s ? scale : 0;
+
+	int n = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RN, insn);
+	int t = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT, insn);
+	int m = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RM, insn);
+	bool is_store;
+	bool is_signed;
+	int regsize;
+	int datasize;
+	u64 offset;
+	u64 address;
+	u64 data;
+
+	if ((opc & 0x2) == 0) {
+		/* store or zero-extending load */
+		is_store = !(opc & 0x1);
+		regsize = size == 0x3 ? 64 : 32;
+		is_signed = false;
+	} else {
+		if (size == 0x3) {
+			if ((opc & 0x1) == 0) {
+				/* prefetch */
+				return 0;
+			}
+			/* undefined */
+			return 1;
+		}
+		/* sign-extending load */
+		is_store = false;
+		if (size == 0x2 && (opc & 0x1) == 0x1) {
+			/* undefined */
+			return 1;
+		}
+		regsize = (opc & 0x1) == 0x1 ? 32 : 64;
+		is_signed = true;
+	}
+
+	datasize = 8 << scale;
+
+	if (n == t && n != 31)
+		return 1;
+
+	offset = pt_regs_read_reg(regs, m);
+	if (extend_len == 32) {
+		offset &= (u32)~0;
+		if (!extend_unsigned)
+			sign_extend64(offset, 31);
+	}
+	offset <<= shift;
+
+	address = regs_get_register(regs, n << 3) + offset;
+
+	if (is_store) {
+		data = pt_regs_read_reg(regs, t);
+		if (align_store(address, datasize / 8, data))
+			return 1;
+	} else {
+		if (align_load(address, datasize / 8, &data))
+			return 1;
+		if (is_signed) {
+			if (regsize == 32)
+				data = sign_extend32(data, datasize - 1);
+			else
+				data = sign_extend64(data, datasize - 1);
+		}
+	}
+
+	return 0;
+}
+
+static int align_ldst_regoff_simdfp(u32 insn, struct pt_regs *regs)
+{
+	const u32 SIZE = GENMASK(31, 30);
+	const u32 OPC = GENMASK(23, 22);
+	const u32 OPTION = GENMASK(15, 13);
+	const u32 S = BIT(12);
+
+	u32 size = FIELD_GET(SIZE, insn);
+	u32 opc = FIELD_GET(OPC, insn);
+	u32 option = FIELD_GET(OPTION, insn);
+	u32 s = FIELD_GET(S, insn);
+	int scale = (opc & 0x2) << 1 | size;
+	int extend_len = (option & 0x1) ? 64 : 32;
+	bool extend_unsigned = !(option & 0x4);
+	int shift = s ? scale : 0;
+
+	int n = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RN, insn);
+	int t = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT, insn);
+	int m = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RM, insn);
+	bool is_store = !(opc & BIT(0));
+	int datasize;
+	u64 offset;
+	u64 address;
+	u64 data_d0, data_d1;
+
+	if ((option & 0x2) == 0)
+		return 1;
+
+	datasize = 8 << scale;
+
+	if (n == t && n != 31)
+		return 1;
+
+	offset = pt_regs_read_reg(regs, m);
+	if (extend_len == 32) {
+		offset &= (u32)~0;
+		if (!extend_unsigned)
+			sign_extend64(offset, 31);
+	}
+	offset <<= shift;
+
+	address = regs_get_register(regs, n << 3) + offset;
+
+	if (is_store) {
+		data_d0 = get_vn_dt(t, 0);
+		if (datasize == 128) {
+			data_d1 = get_vn_dt(t, 1);
+			if (align_store(address, 8, data_d0) ||
+			    align_store(address + 8, 8, data_d1))
+				return 1;
+		} else {
+			if (align_store(address, datasize / 8, data_d0))
+				return 1;
+		}
+	} else {
+		if (datasize == 128) {
+			if (align_load(address, 8, &data_d0) ||
+			    align_load(address + 8, 8, &data_d1))
+				return 1;
+		} else {
+			if (align_load(address, datasize / 8, &data_d0))
+				return 1;
+			data_d1 = 0;
+		}
+		set_vn_dt(t, 0, data_d0);
+		set_vn_dt(t, 1, data_d1);
+	}
+
+	return 0;
+}
+
+static int align_ldst_imm(u32 insn, struct pt_regs *regs)
+{
+	const u32 SIZE = GENMASK(31, 30);
+	const u32 OPC = GENMASK(23, 22);
+
+	u32 size = FIELD_GET(SIZE, insn);
+	u32 opc = FIELD_GET(OPC, insn);
+	bool wback = !(insn & BIT(24)) && !!(insn & BIT(10));
+	bool postindex = wback && !(insn & BIT(11));
+	int scale = size;
+	u64 offset;
+
+	int n = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RN, insn);
+	int t = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT, insn);
+	bool is_store;
+	bool is_signed;
+	int regsize;
+	int datasize;
+	u64 address;
+	u64 data;
+
+	if (!(insn & BIT(24))) {
+		u64 uoffset =
+			aarch64_insn_decode_immediate(AARCH64_INSN_IMM_9, insn);
+		offset = sign_extend64(uoffset, 8);
+	} else {
+		offset = aarch64_insn_decode_immediate(AARCH64_INSN_IMM_12, insn);
+		offset <<= scale;
+	}
+
+	if ((opc & 0x2) == 0) {
+		/* store or zero-extending load */
+		is_store = !(opc & 0x1);
+		regsize = size == 0x3 ? 64 : 32;
+		is_signed = false;
+	} else {
+		if (size == 0x3) {
+			if (FIELD_GET(GENMASK(11, 10), insn) == 0 && (opc & 0x1) == 0) {
+				/* prefetch */
+				return 0;
+			}
+			/* undefined */
+			return 1;
+		}
+		/* sign-extending load */
+		is_store = false;
+		if (size == 0x2 && (opc & 0x1) == 0x1) {
+			/* undefined */
+			return 1;
+		}
+		regsize = (opc & 0x1) == 0x1 ? 32 : 64;
+		is_signed = true;
+	}
+
+	datasize = 8 << scale;
+
+	if (n == t && n != 31)
+		return 1;
+
+	address = regs_get_register(regs, n << 3);
+
+	if (!postindex)
+		address += offset;
+
+	if (is_store) {
+		data = pt_regs_read_reg(regs, t);
+		if (align_store(address, datasize / 8, data))
+			return 1;
+	} else {
+		if (align_load(address, datasize / 8, &data))
+			return 1;
+		if (is_signed) {
+			if (regsize == 32)
+				data = sign_extend32(data, datasize - 1);
+			else
+				data = sign_extend64(data, datasize - 1);
+		}
+		pt_regs_write_reg(regs, t, data);
+	}
+
+	if (wback) {
+		if (postindex)
+			address += offset;
+		if (n == 31)
+			regs->sp = address;
+		else
+			pt_regs_write_reg(regs, n, address);
+	}
+
+	return 0;
+}
+
+static int align_ldst_imm_simdfp(u32 insn, struct pt_regs *regs)
+{
+	const u32 SIZE = GENMASK(31, 30);
+	const u32 OPC = GENMASK(23, 22);
+
+	u32 size = FIELD_GET(SIZE, insn);
+	u32 opc = FIELD_GET(OPC, insn);
+	bool wback = !(insn & BIT(24)) && !!(insn & BIT(10));
+	bool postindex = wback && !(insn & BIT(11));
+	int scale = (opc & 0x2) << 1 | size;
+	u64 offset;
+
+	int n = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RN, insn);
+	int t = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT, insn);
+	bool is_store = !(opc & BIT(0));
+	int datasize;
+	u64 address;
+	u64 data_d0, data_d1;
+
+	if (scale > 4)
+		return 1;
+
+	if (!(insn & BIT(24))) {
+		u64 uoffset =
+			aarch64_insn_decode_immediate(AARCH64_INSN_IMM_9, insn);
+		offset = sign_extend64(uoffset, 8);
+	} else {
+		offset = aarch64_insn_decode_immediate(AARCH64_INSN_IMM_12, insn);
+		offset <<= scale;
+	}
+
+	datasize = 8 << scale;
+
+	address = regs_get_register(regs, n << 3);
+
+	if (!postindex)
+		address += offset;
+
+	if (is_store) {
+		data_d0 = get_vn_dt(t, 0);
+		if (datasize == 128) {
+			data_d1 = get_vn_dt(t, 1);
+			if (align_store(address, 8, data_d0) ||
+			    align_store(address + 8, 8, data_d1))
+				return 1;
+		} else {
+			if (align_store(address, datasize / 8, data_d0))
+				return 1;
+		}
+	} else {
+		if (datasize == 128) {
+			if (align_load(address, 8, &data_d0) ||
+			    align_load(address + 8, 8, &data_d1))
+				return 1;
+		} else {
+			if (align_load(address, datasize / 8, &data_d0))
+				return 1;
+			data_d1 = 0;
+		}
+		set_vn_dt(t, 0, data_d0);
+		set_vn_dt(t, 1, data_d1);
+	}
+
+	if (wback) {
+		if (postindex)
+			address += offset;
+		if (n == 31)
+			regs->sp = address;
+		else
+			pt_regs_write_reg(regs, n, address);
+	}
+
+	return 0;
+}
+
+static int align_ldst_vector_multiple(u32 insn, struct pt_regs *regs)
+{
+	const u32 Q_MASK = BIT(30);
+	const u32 L_MASK = BIT(22);
+	const u32 OPCODE = GENMASK(15, 12);
+	const u32 SIZE = GENMASK(11, 10);
+
+	u32 Q = FIELD_GET(Q_MASK, insn);
+	u32 L = FIELD_GET(L_MASK, insn);
+	u32 opcode = FIELD_GET(OPCODE, insn);
+	u32 size = FIELD_GET(SIZE, insn);
+
+	int t = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT, insn);
+	int n = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RN, insn);
+	int m = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RM, insn);
+	bool wback = !!(insn & BIT(23));
+
+	int datasize = Q ? 128 : 64;
+	int esize = 8 << size;
+	int elements = datasize / esize;
+	int rpt;
+	int selem;
+	u64 address;
+	u64 offs;
+	u64 rval_d0, rval_d1;
+	int tt;
+	int ebytes;
+	int r;
+	int e;
+	int s;
+	u64 data;
+
+	switch (opcode) {
+	case 0: // LD/ST4 (4 registers)
+		rpt = 1;
+		selem = 4;
+		break;
+	case 2: // LD/ST1 (4 registers)
+		rpt = 4;
+		selem = 1;
+		break;
+	case 4: // LD/ST3 (3 registers)
+		rpt = 1;
+		selem = 3;
+		break;
+	case 6: // LD/ST1 (3 registers)
+		rpt = 3;
+		selem = 1;
+		break;
+	case 7: // LD/ST1 (1 register)
+		rpt = 1;
+		selem = 1;
+		break;
+	case 8: // LD/ST2 (2 registers)
+		rpt = 1;
+		selem = 2;
+		break;
+	case 10: // LD/ST1 (2 registers)
+		rpt = 2;
+		selem = 1;
+		break;
+	default:
+		return 1;
+	}
+
+	if (size == 3 && Q == 0 && selem != 1)
+		return 1;
+
+	ebytes = esize / 8;
+
+	address = regs_get_register(regs, n << 3);
+
+	offs = 0;
+
+	for (r = 0; r < rpt; r++) {
+		for (e = 0; e < elements; e++) {
+			tt = (t + r) % 32;
+			for (s = 0; s < selem; s++) {
+				rval_d0 = get_vn_dt(tt, 0);
+				rval_d1 = get_vn_dt(tt, 1);
+				if (L) {
+					if (align_load(address + offs, ebytes, &data))
+						return 1;
+					elem_set(&rval_d1, &rval_d0, e, esize, data);
+					set_vn_dt(tt, 0, rval_d0);
+					set_vn_dt(tt, 1, rval_d1);
+				} else {
+					data = elem_get(rval_d1, rval_d0, e, esize);
+					if (align_store(address + offs, ebytes, data))
+						return 1;
+				}
+				offs += ebytes;
+				tt = (tt + 1) % 32;
+			}
+		}
+	}
+
+	if (wback) {
+		if (m != 31)
+			offs = regs_get_register(regs, m << 3);
+		if (n == 31)
+			regs->sp = address + offs;
+		else
+			pt_regs_write_reg(regs, n, address + offs);
+	}
+
+	return 0;
+}
+
+static int align_ldst_vector_single(u32 insn, struct pt_regs *regs)
+{
+	const u32 Q_MASK = BIT(30);
+	const u32 L_MASK = BIT(22);
+	const u32 R_MASK = BIT(21);
+	const u32 OPCODE = GENMASK(15, 13);
+	const u32 S_MASK = BIT(12);
+	const u32 SIZE = GENMASK(11, 10);
+
+	u32 Q = FIELD_GET(Q_MASK, insn);
+	u32 L = FIELD_GET(L_MASK, insn);
+	u32 R = FIELD_GET(R_MASK, insn);
+	u32 opcode = FIELD_GET(OPCODE, insn);
+	u32 S = FIELD_GET(S_MASK, insn);
+	u32 size = FIELD_GET(SIZE, insn);
+
+	int t = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RT, insn);
+	int n = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RN, insn);
+	int m = aarch64_insn_decode_register(AARCH64_INSN_REGTYPE_RM, insn);
+	bool wback = !!(insn & BIT(23));
+
+	int init_scale = opcode >> 1;
+	int scale = init_scale;
+	int selem = (((opcode & 1) << 1) | R) + 1;
+	bool replicate = false;
+	int index;
+	int datasize;
+	int esize;
+	u64 address;
+	u64 offs;
+	u64 rval_d0, rval_d1;
+	u64 element;
+	int ebytes;
+	int s;
+	u64 data;
+
+	switch (scale) {
+	case 3:
+		if (!L || S)
+			return 1;
+		scale = size;
+		replicate = true;
+		break;
+	case 0:
+		index = (Q << 3) | (S << 2) | size;
+		break;
+	case 1:
+		if (size & 1)
+			return 1;
+		index = (Q << 2) | (S << 1) | (size >> 1);
+		break;
+	case 2:
+		if (size & 2)
+			return 1;
+		if (!(size & 1))
+			index = (Q << 1) | S;
+		else {
+			if (S)
+				return 1;
+			index = Q;
+			scale = 3;
+		}
+		break;
+	}
+
+	datasize = Q ? 128 : 64;
+	esize = 8 << scale;
+
+	ebytes = esize / 8;
+
+	address = regs_get_register(regs, n << 3);
+
+	offs = 0;
+
+	if (replicate) {
+		for (s = 0; s < selem; s++) {
+			if (align_load(address + offs, ebytes, &element))
+				return 1;
+			data = replicate64(element, esize);
+			set_vn_dt(t, 0, data);
+			if (datasize == 128)
+				set_vn_dt(t, 1, data);
+			else
+				set_vn_dt(t, 1, 0);
+			offs += ebytes;
+			t = (t + 1) & 31;
+		}
+	} else {
+		for (s = 0; s < selem; s++) {
+			rval_d0 = get_vn_dt(t, 0);
+			rval_d1 = get_vn_dt(t, 1);
+			if (L) {
+				if (align_load(address + offs, ebytes, &data))
+					return 1;
+				elem_set(&rval_d1, &rval_d0, index, esize, data);
+				set_vn_dt(t, 0, rval_d0);
+				set_vn_dt(t, 1, rval_d1);
+			} else {
+				data = elem_get(rval_d1, rval_d0, index, esize);
+				if (align_store(address + offs, ebytes, data))
+					return 1;
+			}
+			offs += ebytes;
+			t = (t + 1) & 31;
+		}
+	}
+
+	if (wback) {
+		if (m != 31)
+			offs = regs_get_register(regs, m << 3);
+		if (n == 31)
+			regs->sp = address + offs;
+		else
+			pt_regs_write_reg(regs, n, address + offs);
+	}
+
+	return 0;
+}
+
+static int align_ldst(u32 insn, struct pt_regs *regs)
+{
+	const u32 op0 = FIELD_GET(GENMASK(31, 28), insn);
+	const u32 op1 = FIELD_GET(BIT(26), insn);
+	const u32 op2 = FIELD_GET(GENMASK(24, 23), insn);
+	const u32 op3 = FIELD_GET(GENMASK(21, 16), insn);
+	const u32 op4 = FIELD_GET(GENMASK(11, 10), insn);
+
+	if ((op0 & 0x3) == 0x2) {
+		/*
+		 * |------+-----+-----+-----+-----+-----------------------------------------|
+		 * | op0  | op1 | op2 | op3 | op4 | Decode group                            |
+		 * |------+-----+-----+-----+-----+-----------------------------------------|
+		 * | xx10 | -   |  00 | -   | -   | Load/store no-allocate pair (offset)    |
+		 * | xx10 | -   |  01 | -   | -   | Load/store register pair (post-indexed) |
+		 * | xx10 | -   |  10 | -   | -   | Load/store register pair (offset)       |
+		 * | xx10 | -   |  11 | -   | -   | Load/store register pair (pre-indexed)  |
+		 * |------+-----+-----+-----+-----+-----------------------------------------|
+		 */
+
+		if (op1 == 0) { /* V == 0 */
+			/* general */
+			return align_ldst_pair(insn, regs);
+		}
+		/* simdfp */
+		return align_ldst_pair_simdfp(insn, regs);
+	} else if ((op0 & 0x3) == 0x3 &&
+		   (((op2 & 0x2) == 0 && (op3 & 0x20) == 0 && op4 != 0x2) ||
+		    ((op2 & 0x2) == 0x2))) {
+		/*
+		 * |------+-----+-----+--------+-----+---------------------------------------------|
+		 * | op0  | op1 | op2 |    op3 | op4 | Decode group                                |
+		 * |------+-----+-----+--------+-----+---------------------------------------------|
+		 * | xx11 | -   |  0x | 0xxxxx |  00 | Load/store register (unscaled immediate)    |
+		 * | xx11 | -   |  0x | 0xxxxx |  01 | Load/store register (immediate post-indexed |
+		 * | xx11 | -   |  0x | 0xxxxx |  11 | Load/store register (immediate pre-indexed) |
+		 * | xx11 | -   |  1x |      - |   - | Load/store register (unsigned immediate)    |
+		 * |------+-----+-----+--------+-----+---------------------------------------------|
+		 */
+
+		if (op1 == 0) {  /* V == 0 */
+			/* general */
+			return align_ldst_imm(insn, regs);
+		}
+		/* simdfp */
+		return align_ldst_imm_simdfp(insn, regs);
+	} else if ((op0 & 0x3) == 0x3 && (op2 & 0x2) == 0 &&
+		   (op3 & 0x20) == 0x20 && op4 == 0x2) {
+		/*
+		 * |------+-----+-----+--------+-----+---------------------------------------|
+		 * | op0  | op1 | op2 |    op3 | op4 |                                       |
+		 * |------+-----+-----+--------+-----+---------------------------------------|
+		 * | xx11 | -   |  0x | 1xxxxx |  10 | Load/store register (register offset) |
+		 * |------+-----+-----+--------+-----+---------------------------------------|
+		 */
+		if (op1 == 0) { /* V == 0 */
+			/* general */
+			return align_ldst_regoff(insn, regs);
+		}
+		/* simdfp */
+		return align_ldst_regoff_simdfp(insn, regs);
+	} else if ((op0 & 0xb) == 0 && op1 == 1 &&
+		   ((op2 == 0 && op3 == 0) || (op2 == 1 && ((op3 & 0x20) == 0)))) {
+		/*
+		 * |------+-----+-----+--------+-----+---------------------------------------------|
+		 * | op0  | op1 | op2 |    op3 | op4 |                                             |
+		 * |------+-----+-----+--------+-----+---------------------------------------------|
+		 * | 0x00 |   1 |  00 | 000000 |   - | Advanced SIMD load/store multiple structure |
+		 * | 0x00 |   1 |  01 | 0xxxxx |   - | Advanced SIMD load/store multiple structure |
+		 * |      |     |     |        |     |   (post-indexed)                            |
+		 * |------+-----+-----+--------+-----+---------------------------------------------|
+		 */
+		return align_ldst_vector_multiple(insn, regs);
+	} else if ((op0 & 0xb) == 0 && op1 == 1 &&
+		   ((op2 == 2 && ((op3 & 0x1f) == 0)) || op2 == 3)) {
+		/*
+		 * |------+-----+-----+--------+-----+-------------------------------------------|
+		 * | op0  | op1 | op2 |    op3 | op4 |                                           |
+		 * |------+-----+-----+--------+-----+-------------------------------------------|
+		 * | 0x00 |   1 |  10 | x00000 |   - | Advanced SIMD load/store single structure |
+		 * | 0x00 |   1 |  11 |      - |   - | Advanced SIMD load/store single structure |
+		 * |      |     |     |        |     |   (post-indexed)                          |
+		 * |------+-----+-----+--------+-----+-------------------------------------------|
+		 */
+		return align_ldst_vector_single(insn, regs);
+	} else
+		return 1;
+}
+
+int do_alignment_fixup(unsigned long addr, unsigned int esr,
+		       struct pt_regs *regs)
+{
+	u32 insn;
+	int res;
+
+	if (user_mode(regs)) {
+		__le32 insn_le;
+
+		if (!is_ttbr0_addr(addr))
+			return 1;
+
+		if (get_user(insn_le,
+			     (__le32 __user *)instruction_pointer(regs)))
+			return 1;
+		insn = le32_to_cpu(insn_le);
+	} else {
+		if (aarch64_insn_read((void *)instruction_pointer(regs), &insn))
+			return 1;
+	}
+
+	if (__aarch64_insn_is_class_ldst(insn))
+		res = align_ldst(insn, regs);
+	else if (__aarch64_insn_is_dc_zva(insn))
+		res = align_dc_zva(addr, regs);
+	else
+		res = 1;
+
+	if (!res) {
+		perf_sw_event(PERF_COUNT_SW_ALIGNMENT_FAULTS, 1, regs, regs->pc);
+		arm64_skip_faulting_instruction(regs, AARCH64_INSN_SIZE);
+	}
+	return res;
+}
diff --git a/arch/arm64/mm/fault.c b/arch/arm64/mm/fault.c
index ef63651099a9d..381190e5090ce 100644
--- a/arch/arm64/mm/fault.c
+++ b/arch/arm64/mm/fault.c
@@ -789,8 +789,9 @@ static int __kprobes do_translation_fault(unsigned long far,
 static int do_alignment_fault(unsigned long far, unsigned long esr,
 			      struct pt_regs *regs)
 {
-	if (IS_ENABLED(CONFIG_COMPAT_ALIGNMENT_FIXUPS) &&
-	    compat_user_mode(regs))
+	if (!compat_user_mode(regs))
+		return do_alignment_fixup(far, esr, regs);
+	else if (IS_ENABLED(CONFIG_COMPAT_ALIGNMENT_FIXUPS))
 		return do_compat_alignment_fixup(far, regs);
 	do_bad_area(far, esr, regs);
 	return 0;
diff --git a/Documentation/arch/arm64/silicon-errata.rst b/Documentation/arch/arm64/silicon-errata.rst
index b42fea07c5cec..793f095e6b200 100644
--- a/Documentation/arch/arm64/silicon-errata.rst
+++ b/Documentation/arch/arm64/silicon-errata.rst
@@ -53,6 +53,8 @@ stable kernels.
 | Allwinner      | A64/R18         | UNKNOWN1        | SUN50I_ERRATUM_UNKNOWN1     |
 +----------------+-----------------+-----------------+-----------------------------+
 +----------------+-----------------+-----------------+-----------------------------+
+| Ampere         | Altra           | #82288          | ALTRA_ERRATUM_82288         |
++----------------+-----------------+-----------------+-----------------------------+
 | Ampere         | AmpereOne       | AC03_CPU_38     | AMPERE_ERRATUM_AC03_CPU_38  |
 +----------------+-----------------+-----------------+-----------------------------+
 | Ampere         | AmpereOne AC04  | AC04_CPU_10     | AMPERE_ERRATUM_AC03_CPU_38  |
diff --git a/arch/arm64/Kconfig b/arch/arm64/Kconfig
index 100570a048c5e..03cbc5e7b5529 100644
--- a/arch/arm64/Kconfig
+++ b/arch/arm64/Kconfig
@@ -459,6 +459,27 @@ config AMPERE_ERRATUM_AC03_CPU_38
 config ARM64_WORKAROUND_CLEAN_CACHE
 	bool
 
+config ALTRA_ERRATUM_82288
+	bool "Ampere Altra: 82288: PCIE_65: PCIe Root Port outbound write combining issue"
+	default y
+	help
+	  This option adds an alternative code sequence to work around
+	  Ampere Altra erratum 82288.
+
+	  PCIe device drivers may map MMIO space as Normal, non-cacheable
+	  memory attribute (e.g. Linux kernel drivers mapping MMIO
+	  using ioremap_wc). This may be for the purpose of enabling write
+	  combining or unaligned accesses. This can result in data corruption
+	  on the PCIe interface’s outbound MMIO writes due to issues with the
+	  write-combining operation.
+
+	  The workaround modifies software that maps PCIe MMIO space as Normal,
+	  non-cacheable memory (e.g. ioremap_wc) to instead Device,
+	  non-gatheringmemory (e.g. ioremap). And all memory operations on PCIe
+	  MMIO space must be strictly aligned.
+
+	  If unsure, say Y.
+
 config ARM64_ERRATUM_826319
 	bool "Cortex-A53: 826319: System might deadlock if a write cannot complete until read data is accepted"
 	default y
diff --git a/arch/arm64/include/asm/pci.h b/arch/arm64/include/asm/pci.h
index 016eb6b46dc07..050f19f1149d5 100644
--- a/arch/arm64/include/asm/pci.h
+++ b/arch/arm64/include/asm/pci.h
@@ -18,6 +18,10 @@
 
 #define arch_can_pci_mmap_wc() 1
 
+#ifdef CONFIG_ALTRA_ERRATUM_82288
+extern struct static_key_false have_altra_erratum_82288;
+#endif
+
 /* Generic PCI */
 #include <asm-generic/pci.h>
 
diff --git a/arch/arm64/include/asm/pgtable.h b/arch/arm64/include/asm/pgtable.h
index 6986345b537ab..8c9cd6c5054a1 100644
--- a/arch/arm64/include/asm/pgtable.h
+++ b/arch/arm64/include/asm/pgtable.h
@@ -258,11 +258,6 @@ static inline pte_t pte_mkyoung(pte_t pte)
 	return set_pte_bit(pte, __pgprot(PTE_AF));
 }
 
-static inline pte_t pte_mkspecial(pte_t pte)
-{
-	return set_pte_bit(pte, __pgprot(PTE_SPECIAL));
-}
-
 static inline pte_t pte_mkcont(pte_t pte)
 {
 	return set_pte_bit(pte, __pgprot(PTE_CONT));
@@ -707,6 +702,27 @@ static inline void set_pud_at(struct mm_struct *mm, unsigned long addr,
 	__pgprot_modify(prot, PTE_ATTRINDX_MASK, \
 			PTE_ATTRINDX(MT_NORMAL_NC) | PTE_PXN | PTE_UXN)
 
+#ifdef CONFIG_ALTRA_ERRATUM_82288
+extern struct static_key_false have_altra_erratum_82288;
+#endif
+
+static inline pte_t pte_mkspecial(pte_t pte)
+{
+#ifdef CONFIG_ALTRA_ERRATUM_82288
+	phys_addr_t phys = __pte_to_phys(pte);
+	pgprot_t prot = __pgprot(pte_val(pte) & ~__phys_to_pte_val(__pte_to_phys(__pte(~0ull))));
+
+	if (static_branch_unlikely(&have_altra_erratum_82288) &&
+	    (phys < 0x80000000 ||
+	     (phys >= 0x200000000000 && phys < 0x400000000000) ||
+	     (phys >= 0x600000000000 && phys < 0x800000000000))) {
+		pte = __pte(__phys_to_pte_val(phys) | pgprot_val(pgprot_device(prot)));
+	}
+#endif
+
+	return set_pte_bit(pte, __pgprot(PTE_SPECIAL));
+}
+
 #define __HAVE_PHYS_MEM_ACCESS_PROT
 struct file;
 extern pgprot_t phys_mem_access_prot(struct file *file, unsigned long pfn,
diff --git a/arch/arm64/mm/ioremap.c b/arch/arm64/mm/ioremap.c
index 6cc0b7e7eb038..ed48efdd39c14 100644
--- a/arch/arm64/mm/ioremap.c
+++ b/arch/arm64/mm/ioremap.c
@@ -14,6 +14,19 @@ int arm64_ioremap_prot_hook_register(ioremap_prot_hook_t hook)
 	return 0;
 }
 
+#ifdef CONFIG_ALTRA_ERRATUM_82288
+DEFINE_STATIC_KEY_FALSE(have_altra_erratum_82288);
+
+static bool is_altra_pci(phys_addr_t phys_addr, size_t size)
+{
+	phys_addr_t end = phys_addr + size;
+
+	return (phys_addr < 0x80000000 ||
+		(end > 0x200000000000 && phys_addr < 0x400000000000) ||
+		(end > 0x600000000000 && phys_addr < 0x800000000000));
+}
+#endif
+
 void __iomem *ioremap_prot(phys_addr_t phys_addr, size_t size,
 			   unsigned long prot)
 {
@@ -37,6 +50,11 @@ void __iomem *ioremap_prot(phys_addr_t phys_addr, size_t size,
 		return NULL;
 	}
 
+#ifdef CONFIG_ALTRA_ERRATUM_82288
+	if (static_branch_unlikely(&have_altra_erratum_82288) && is_altra_pci(phys_addr, size))
+		pgprot = pgprot_device(pgprot);
+#endif
+
 	return generic_ioremap_prot(phys_addr, size, pgprot);
 }
 EXPORT_SYMBOL(ioremap_prot);
diff --git a/drivers/pci/quirks.c b/drivers/pci/quirks.c
index 76f4df75b08a1..770b24c2dc905 100644
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@@ -6270,6 +6270,15 @@ DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_XILINX, 0x5021, of_pci_make_dev_node);
 DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_REDHAT, 0x0005, of_pci_make_dev_node);
 DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_EFAR, 0x9660, of_pci_make_dev_node);
 
+#ifdef CONFIG_ALTRA_ERRATUM_82288
+static void quirk_altra_erratum_82288(struct pci_dev *dev)
+{
+	pr_info_once("Write combining PCI maps disabled due to hardware erratum\n");
+	static_branch_enable(&have_altra_erratum_82288);
+}
+DECLARE_PCI_FIXUP_EARLY(PCI_VENDOR_ID_AMPERE, 0xe100, quirk_altra_erratum_82288);
+#endif
+
 /*
  * Devices known to require a longer delay before first config space access
  * after reset recovery or resume from D3cold:

jmichaud@localhost-live:~/kernel$ 

```
