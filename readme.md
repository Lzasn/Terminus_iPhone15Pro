<h1 align="center">Terminus</h1>

<p align="center"><sub>Apple Neural Engine kernel read/write primitive for iOS 27.0–27.2.1</sub></p>

<p align="center">
  <a href="readme.zh-CN.md">简体中文</a> · <b>English</b>
</p>

<p align="center">
  <img alt="iOS 27.0–27.2.1" src="https://img.shields.io/badge/iOS-27.0--27.2.1-blue">
  <img alt="iPhone 15 Pro · 24B156" src="https://img.shields.io/badge/iPhone%2015%20Pro-24B156-success">
  <img alt="KRW validated" src="https://img.shields.io/badge/KRW-validated-success">
  <a href="#license"><img alt="License GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-blue"></a>
</p>

Terminus is an Apple Neural Engine kernel read/write primitive supporting iOS
27.0 through 27.2.1. It uses exact machine/build profiles to resolve KASLR,
prepare the required ANE models and expose serialized kernel buffer I/O, and
has been tested on the device/build pairs listed below. iOS 26.x and iOS 18.x
are not susceptible to this bug.

> [!IMPORTANT]
> **Status:** validated on iPhone 15 Pro (`iPhone16,1`) / iOS 27.2.1 (`24B156`).

The repository also includes a demo that uses Terminus to demonstrate
RemoteCall access to and interaction with SpringBoard.

The Demo does not currently run on iPhone 15 Pro (technical issue). KASLR and KRW initialization pass, and SpringBoard is located; after the JOP write, later steps still require kernel reads, while the ANE model loader keeps returning `Program load failed — no memory`. The worker thread then blocks on a kernel mutex. This leads to a watchdog timeout or a kernel data abort in the ANE driver, and the device reboots. The UI stays at “finding SpringBoard…”, and RemoteCall installation never completes.

## ANE parser bug

ANE models describe their inputs and outputs as numbered planes. As of iOS
27.2.1, the HWX parser trusted the plane ID supplied by each `PlanarMap`
through property `0x581`, even though only values 0 through 3 were valid. It
then used that number as an index into temporary stack and heap tables. A much
larger ID could therefore make the parser read or overwrite 32-bit values
outside those tables.

Terminus arranges otherwise valid HWX graphs so those misplaced writes become
useful zero and unsigned-max kernel stores. It combines them with a normal
kernel copyout path to provide the read/write primitive below.

Apple fixed the issue in iOS 27.3 beta 1 (`24C5037i`) by rejecting plane IDs
above 3 before they reach the vulnerable code.


---

## Primitive

Terminus uses ANE operations to redirect a `host_statistics64` cache for
kernel reads and to compose kernel writes. It restores the affected cache
state before returning to the caller. H12 targets can keep an acknowledged
bulk session open for repeated operations. The public API is in
[krw.h](sources/krw/krw.h).

On iPad mini (A17 Pro), `iPad16,1`, and iPhone SE (2nd generation),
`iPhone12,8`, with build `24B156`, `krw_init` uses ANE to set up one Unix
socket. The kernel manages its receive queue. Terminus then waits for ANE
work to finish. Later `krw_kreadbuf` and `krw_kwritebuf`
calls use the socket without loading an ANE model. Each socket call accesses
at most eight bytes within one 16 KiB kernel page. Writes check the copied
bytes. If a step fails, they try to restore the original bytes. One public
write is limited to 1 MiB. The caller must supply a mapped kernel address.

For these targets, build with `ARCHS=arm64e`. `RUN TESTS` or `--auto` checks
a kernel read and an eight-byte write and restore, makes 128 more reads after
ANE stops, and calls `krw_deinit`. Deinitialization restores the socket queue
and releases both file descriptors and the locked app page. Five earlier
physical-device runs passed 50,000 reads and 2,500 write-and-restore cycles
in total, with no reported operation or cleanup failure. These five runs do
not measure long-term reliability. The iPhone SE socket route uses addresses
verified in its exact kernelcache.

### How the stable carrier works

During `krw_init`, ANE finds the app's socket and the kernel address that
maps the same physical memory as one locked 16 KiB app page. The app puts a
synthetic `mbuf` header, the metadata for a socket message, on that page.
One ANE write points the kernel-owned receive queue's tail at this header.
Terminus then stops ANE.

For each chunk, the app sets the header's data address to a mapped kernel
address supplied by the caller. `recv(MSG_PEEK)` copies up to eight bytes
from that address; `send` copies up to eight bytes to it. Writes are read
back, with a restore attempt on failure. `krw_deinit` restores the queue,
closes the sockets, and unlocks and unmaps the page.


---

## KASLR slide recovery

Terminus now recovers the slide from freed kernel-stack pages. A truncated
LZFSE `bvxn` stream makes a sandboxed compressed-file read return pages that
the decompressor did not initialize. The resolver grooms freed kernel stacks,
recognizes frame chains, and votes their saved return addresses against the
exact kernelcache. It publishes a slide only when the leading vote has at
least 12 distinct return addresses and twice the runner-up's support.

This is the repository's sole KASLR resolver. On a cold run, Terminus uses the
vendored `libgrabkernel2` path to download the current machine/build
kernelcache from Apple's firmware CDN and caches it under the app's Caches
directory. A bundled `kernelcache.<profile>` or `kernelcache` resource can be
used for offline runs. In either case the resolver checks the kernel UUID (or
the running `kern.version` when UUID access is restricted) and then checks the
static kernel base against the exact Terminus target profile.

The LZFSE disclosure is fixed in iOS 27.3. Terminus's supported 27.0 through
27.2.1 builds remain in range; a fixed build fails closed after the trigger
stops returning pages.


---

## Device support

Support is tied to an exact device and OS build, not an iOS version alone.
This fork keeps only the iPhone 15 Pro (`iPhone16,1`) / iOS 27.2.1 (`24B156`)
profile:

| Device | iOS version | Build | Status |
| --- | --- | --- | --- |
| iPhone 15 Pro (`iPhone16,1`) | 27.2.1 | `24B156` | ✅ validated |

The [iPhone16,1 / 24B156 profile](device_profiles/iphone16,1-24b156.json) is
validated on an iPhone 15 Pro. Its kernel addresses,
host_statistics64 slots and scratch window come from the exact build's
kernelcache, its ANE geometry from `AppleH16ANEInterface`, and the standard
kernel I/O proof and probe pass with `Capabilities: 0xfef`. The profile also
works with its kernelcache bundled in the app; the 8 GB device needs a 1.5 GiB
KASLR squeeze margin.

### Verification

<p align="center">
  <a href="docs/iphone16,1-24b156/krw-proof-iphone16,1-24b156.jpg"><img src="docs/iphone16,1-24b156/krw-proof-iphone16,1-24b156.jpg" alt="KRW proof PASS on iPhone 15 Pro (24B156)" width="320"></a>
</p>

The screen shows: `KRW PROOF PASS total_ms=72029`, kernel slide `0x4aec0000`, capabilities `0xfef`.

Upstream Terminus listed other device/build pairs. Their profiles and
per-device data are not included in this fork.


## Building the KRW validation app

`Terminus.xcodeproj` builds the standalone `Terminus` app used to verify KRW. The build environment requires macOS 26+ (Apple Silicon), a full Xcode 27 with the iOS SDK, and `xcodebuild`.

```sh
xcodebuild -project Terminus.xcodeproj -target Terminus -configuration Debug \
  -sdk iphoneos ARCHS=arm64e ONLY_ACTIVE_ARCH=NO \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" build
```

Copy `resources/kernelcache.iphone16,1-24B156` into `Terminus.app/` before packaging. After signing and installing, tap `RUN TESTS` or launch with `--auto`. A pass ends with `KRW PROOF PASS` and `== PASS ==`. `--kaslr-only` only resolves the slide; `--krw-proof` runs the standard probe during init; `--fast-bulk-rw-proof` runs the bulk probe during init.

---

## Credits

- [0xjohnny](https://x.com/0xjohnny) for developing the ANE kernel exploit.
- [@ecc521](https://x.com/ecc521) for the freed-page KASLR slide resolver.
- [forcequit](https://x.com/forcequitOS) for the RemoteCall work.
- [Lzasn](https://github.com/Lzasn) for validating that KRW works on an iPhone 15 Pro.
- [htrowii](https://x.com/htrowii) for ANE research that helped exploit the
  bug.
- [weezerOSINT](https://x.com/weezerOSINT) for facilitating the team effort
  and creating [Zword](https://github.com/sai2fast/zword), used for high-speed
  reverse engineering.

### Additional credits

- [libgrabkernel2](https://github.com/alfiecg24/libgrabkernel2) by
  [Alfie CG](https://github.com/alfiecg24) for exact-build kernelcache
  downloading.
- [XPF](https://github.com/opa334/XPF) by opa334.
- [darksword-kexploit-fun](https://github.com/wh1te4ever/darksword-kexploit-fun)
  by wh1te4ever.
- [Dopamine](https://github.com/opa334/Dopamine) by opa334.
- [libkrw](https://github.com/Siguza/libkrw) by Siguza.


---

## License

Terminus is licensed under the GNU General Public License 3.0, with exceptions to [Dopamine](https://github.com/opa334/Dopamine) and any **open-source, MIT licensed** forks derived from Dopamine.
