# Debug 1: OTSDAQ + CAEN A3818: "Configure" Stalls 

A routine software update likely installed a new Linux kernel. After reboot, the system is running that new kernel, but the out-of-tree **CAEN A3818** driver (a3818.ko) wasn’t rebuilt for it. When OTSDAQ tries to talk to the hardware during Configure, the kernel can’t load the driver, so the BoardReader never gets to the CAEN register readbacks and the log “cuts off.”

- **Symptom:** Run Control “Configure” hangs; BoardReader log stops early.

- **Root cause:** a3818.ko missing for the current kernel (post-update).

- **Fix (high level):** Install the matching kernel dev headers, then rebuild & install the A3818 driver for this kernel, and load it.

- **One-liner summary:** New kernel installed → old driver doesn’t match → rebuild a3818.ko for $(uname -r) and load it (modprobe a3818).
---

## 1) Error You'll See

### Command

```bash
modprobe a3818
```

### Error
```bash 
FATAL: Module a3818 not found in directory /lib/modules/5.14.0-570.39.1.el9_6.x86_64
```
**Meaning:** The kernel is looking for a3818.ko for the currently running kernel version and can’t find it. This usually happens right after a kernel update: the new kernel is installed, but the out-of-tree driver (A3818) hasn’t been rebuilt for it yet.

## 2) Confirm the Kernel
```bash
uname -r
```
Make sure this matches the version shown in the error path. If yes, you’re definitely missing the driver for this kernel.

## 3) Install build prerequisites for this kernel [THIS STEP IS NOT ALWAYS NEEDED]
(As root; AlmaLinux 9)
```bash
dnf install -y kernel-devel-$(uname -r) kernel-headers-$(uname -r) gcc make dkms elfutils-libelf-devel

```

## 4) Rebuild and install the A3818 driver
```bash
cd /home/nfs/emdaq/caen/A3818Drv-1.6.7/
make clean
make
make install    
```

Check if you get error as before on not:

```bash
modprobe a3818
```
## 5) Why this happens (software update & kernel 101)

- Kernel = the OS core. Drivers like a3818.ko plug into it.

- Software updates sometimes include a new kernel. After reboot, you’re running that new version.

- Out-of-tree drivers must be rebuilt for each kernel version. Until you do, modprobe can’t find/load them and hardware I/O (OTSDAQ Configure) stalls.
