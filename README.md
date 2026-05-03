© 2026–present <strong>Harald Rudell</strong> <harald.rudell@gmail.com> (<a href=https://haraldrudell.github.io/haraldrudell/ >https://haraldrudell.github.io/haraldrudell/)</a>

# macOS-M-UTM-x86_64-command-window

<strong>What is it?</strong><br />
A macOS Tahoe Intel command-window on Apple Arm M

Tahoe is last macOS to support Intel. 2020 was last year with Intel Macs.

<strong>Why do I need it?</strong><br />
Allow cross compiling on Apple M for Intel processors.
As of 2026, cross-compile for C and Go cgo is not available.

<strong>What is the alternative?</strong><br />
Dedicated Intel hardware and fan noise. Idiots run Intel.

## Does It Work? Yes

<pre>
M5Max % <strong>echo $(uname -m) $(sw_vers -productVersion)</strong>
arm64 26.4.1
M5Max % <strong>ssh -oHostKeyAlias=c144 192.168.64.6</strong>
iMac % <strong>echo $(uname -m) $(sw_vers -productVersion)</strong>
x86_64 26.4.1
</pre>

sshfs file sharing from host:
<pre>M5Max % <strong>ls /opt</strong>
darwin-amd64 linux-amd64</pre>

© 2026–present <strong>Harald Rudell</strong> <harald.rudell@gmail.com> (<a href=https://haraldrudell.github.io/haraldrudell/ >https://haraldrudell.github.io/haraldrudell/)</a>

## How slow is it? 1,128×

Running M5 Max on a single core costs 6×.

Emulating x86_64 using qemu, single-threaded tiny code generator and one vCPU costs 188×.

<pre>
M5Max % <strong>/usr/bin/time -p sh -c 'echo "scale=0; for(i=1;i<=200000;i++) i*i" | bc' 2>&1 | awk '/real/ {print 200000 / $2}'</strong>
909091
iMac % <strong>/usr/bin/time -p sh -c 'echo "scale=0; for(i=1;i<=200000;i++) i*i" | bc' 2>&1 | awk '/real/ {print 200000 / $2}'</strong>
4632.85
</pre>

* Apple has a hardware feature TSO, total store ordering, use by Rosetta but withholds this from qemu
* qemu has not implemented the thread-safety requried for Arm processors
* Therefore, only one execution unit can be used or macOS is unstable

qemu will go the way of the dinosaurs along with Intel .

## What’s the UTM

* Haswell-noTSX cpus=1 tb-size=1024 virtio-vga
* 4 KiB VirtIO media
* VirtIO networking

.



Artifacts for running macOS:
* OpenCore-comlog.disk.img

.

Artifacts for installation on Linux:
* OVMF_CODE.fd
* OVMF_VARS_1920x1080.fd
* OpenCore-c144-260428-0013.disk.img

.

UTM Notes
* every time OpenCore is updated, the UTM VirtIO disk must be deleted and re-added for changes to take effect because of how UTM was designed. Select OpenCore-comlog.disk.img
* every time UTM is launched, the None (Advanced) disk must be deledted and re-added because UTM does not as of v5.0.2-beta handle 4 KiB VirtIO media. Select your installed macOS image

## Confidence

Someone used exactly this. It once worked. It can be made to work again.

## Prior Work and Dependencies

* OpenCore 1.04 required to boot apfs, Apple file system<br />
<a>https://github.com/Coopydood/ultimate-macOS-KVM</a> a0b15705
* Apple install media for macOS Tahoe 26.4.1
* ovmf, open virtual machine firmware required to boot UEFI, VirtIO media and emulate NVRAM<br>also from ultimate-macOS-KVM, 3.5 MiB CODE, 528 KiB VARS
* any x86_64 processor to run macOS installer, in this case 64 GiB Intel i5-8500B Coffe-Lake 6-core 4.1 GHz

<a href=./LICENSE>ISC License</a><br />
<br />
© 2026–present Harald Rudell <harald.rudell@gmail.com> (https://haraldrudell.github.io/haraldrudell/)
