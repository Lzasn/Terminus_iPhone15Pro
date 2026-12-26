<h1 align="center">Terminus</h1>

<p align="center"><sub>面向 iOS 27.0–27.2.1 的 Apple 神经网络引擎内核读写原语</sub></p>

<p align="center">
  <b>简体中文</b> · <a href="readme.md">English</a>
</p>

<p align="center">
  <img alt="iOS 27.0–27.2.1" src="https://img.shields.io/badge/iOS-27.0--27.2.1-blue">
  <img alt="iPhone 15 Pro · 24B156" src="https://img.shields.io/badge/iPhone%2015%20Pro-24B156-success">
  <img alt="KRW validated" src="https://img.shields.io/badge/KRW-validated-success">
  <a href="#许可证"><img alt="License GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-blue"></a>
</p>

Terminus 是一个面向 iOS 27.0 到 27.2.1 的 Apple 神经网络引擎（ANE）内核读写原语。它用精确到机型和构建版本的 profile 恢复 KASLR、准备所需的 ANE 模型，并提供串行化的内核缓冲区 I/O；已在下面列出的设备/构建组合上测试过。iOS 26.x 和 iOS 18.x 不受这个漏洞影响。

> [!IMPORTANT]
> **状态：** 已在 iPhone 15 Pro（`iPhone16,1`）/ iOS 27.2.1（`24B156`）上通过验证。

仓库还包含一个基于 Terminus 的 Demo，用来演示通过 RemoteCall 访问和操作 SpringBoard。

该 Demo 目前在 iPhone 15 Pro 上尚未成功运行（技术原因）。KASLR 与 KRW 初始化均能通过，也可定位到 SpringBoard；但在 JOP 写入之后，后续步骤仍需读取内核内存，此时 ANE 模型加载持续返回 `Program load failed — no memory`。worker 线程随后阻塞于内核 mutex，watchdog 超时，或 ANE 驱动发生 kernel data abort，导致设备重启。界面停留在“finding SpringBoard…”，RemoteCall 安装未能完成。

## ANE 解析器漏洞

ANE 模型把输入和输出描述为带编号的 plane。到 iOS 27.2.1 为止，HWX 解析器通过属性 `0x581` 直接信任每个 `PlanarMap` 提供的 plane ID，而有效值只有 0 到 3。解析器随后拿这个数字去索引栈上和堆上的临时表。一个远大于 3 的 ID 就能让解析器越界读写这些表之外的 32 位值。

Terminus 把本来合法的 HWX 图稍作安排，让这些错位写入变成有用的“清零”和“无符号最大值”内核写。再配合一条普通的内核 copyout 路径，就得到下面的读写原语。

Apple 在 iOS 27.3 beta 1 (`24C5037i`) 里修复了这个问题：在进入易受攻击的代码前就拒绝大于 3 的 plane ID。


---

## 原语

Terminus 用 ANE 操作重定向 `host_statistics64` 的缓存来读内核，并通过组合写入来写内核。返回调用者前，它会恢复受影响的缓存状态。H12 目标设备可以保持一个已确认的 bulk 会话，用于重复操作。公共 API 在 [krw.h](sources/krw/krw.h)。

在 iPad mini (A17 Pro, `iPad16,1`) 和 iPhone SE（第二代, `iPhone12,8`）的 `24B156` 构建上，`krw_init` 用 ANE 建立一条 Unix socket。内核负责它的接收队列。Terminus 随后等待 ANE 工作完成。之后的 `krw_kreadbuf` 和 `krw_kwritebuf` 调用直接用这条 socket，不再加载 ANE 模型。每次 socket 调用访问一个 16 KiB 内核页内最多 8 个字节。写操作会回读校验；某一步失败会尝试恢复原字节。单次公开写的上限是 1 MiB。调用者必须提供已映射的内核地址。

这些目标设备用 `ARCHS=arm64e` 构建。`RUN TESTS` 或 `--auto` 会检查一次内核读、一次 8 字节写与恢复、在 ANE 停止后再做 128 次读，并调用 `krw_deinit`。反初始化会恢复 socket 队列，释放两个文件描述符和锁住的 app 页。此前五次实体设备运行共完成了 50,000 次读和 2,500 次写-恢复循环，没有报告操作或清理失败。这五次不代表长期稳定性。iPhone SE 的 socket 路线用的是它那份 exact kernelcache 里验证过的地址。

### 稳定载体如何工作

`krw_init` 期间，ANE 找到 app 的 socket 以及一个内核地址——它映射到同一个被锁住的 16 KiB app 页。app 把一份合成的 `mbuf` 头（socket 消息的元数据）放在这个页上。一次 ANE 写把内核持有的接收队列队尾指向这个头。然后 Terminus 停掉 ANE。

每个块，app 把头里的数据地址设成调用者提供的已映射内核地址。`recv(MSG_PEEK)` 从该地址拷最多 8 字节；`send` 往该地址拷最多 8 字节。写会回读，失败时尝试恢复。`krw_deinit` 恢复队列、关闭 socket、解锁并解除映射这一页。


---

## KASLR slide 恢复

Terminus 现在从已释放的内核栈页里恢复 slide。截断的 LZFSE `bvxn` 流会让沙盒内的压缩文件读取返回解压器未初始化的页。解析器整理（groom）已释放的内核栈，识别帧链，并让保存的返回地址对 exact kernelcache 投票。只有头名至少有 12 个不同的返回地址、且支持数是第二名两倍时，才发布 slide。

这是仓库中唯一的 KASLR 解析器。冷启动时，Terminus 通过内置的 `libgrabkernel2` 路径从 Apple 固件 CDN 下载当前机器/构建版本的 kernelcache，并缓存在 app 的 Caches 目录。也可以使用随包携带的 `kernelcache.<profile>` 或 `kernelcache` 资源做离线运行。两种情况下，解析器都会先核对内核 UUID（在 UUID 访问受限时核对运行中的 `kern.version`），再把静态内核基址和 Terminus 的目标 profile 对齐。

LZFSE 泄露在 iOS 27.3 已修复。Terminus 支持的 27.0 到 27.2.1 构建仍在受影响范围；在已修复的构建上，触发点不再返回页后流程会关闭失败。


---

## 设备支持

支持状态绑定到确切的设备和 OS 构建，而不是仅 iOS 版本。
这个 fork 只保留 iPhone 15 Pro（`iPhone16,1`）/ iOS 27.2.1（`24B156`）的 profile：

| 设备 | iOS 版本 | 构建 | 状态 |
| --- | --- | --- | --- |
| iPhone 15 Pro (`iPhone16,1`) | 27.2.1 | `24B156` | ✅ 已验证 |

该 [iPhone16,1 / 24B156 profile](device_profiles/iphone16,1-24b156.json) 已在 iPhone 15 Pro 上通过验证。它的内核地址、`host_statistics64` 槽位和 scratch 窗口来自该构建的 exact kernelcache，ANE 几何来自 `AppleH16ANEInterface`，标准内核 I/O 证明和 probe 以 `Capabilities: 0xfef` 通过。这个 profile 也可以使用随 app 携带的 kernelcache；8 GB 设备需要 1.5 GiB 的 KASLR squeeze margin。

### 验证

<p align="center">
  <a href="docs/iphone16,1-24b156/krw-proof-iphone16,1-24b156.jpg"><img src="docs/iphone16,1-24b156/krw-proof-iphone16,1-24b156.jpg" alt="iPhone 15 Pro（24B156）上的 KRW proof PASS" width="320"></a>
</p>

显示：`KRW PROOF PASS total_ms=72029`，kernel slide `0x4aec0000`，capabilities `0xfef`。

上游 Terminus 还列了其他设备/构建组合。这个 fork 不包含它们的 profile 和设备数据。


## 编译并验证 KRW

`Terminus.xcodeproj` 里的 `Terminus` app 是独立的 KRW 验证程序。构建环境需要 macOS 26+（Apple Silicon 芯片）、带 iOS SDK 的完整 Xcode 27 和 xcodebuild。

```sh
xcodebuild -project Terminus.xcodeproj -target Terminus -configuration Debug \
  -sdk iphoneos ARCHS=arm64e ONLY_ACTIVE_ARCH=NO \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" build
```

打包前把 `resources/kernelcache.iphone16,1-24B156` 复制进 `Terminus.app/`。签名安装后点 `RUN TESTS`，或用 `--auto` 启动。通过时会看到 `KRW PROOF PASS` 和 `== PASS ==`。`--kaslr-only` 只解析 slide；`--krw-proof` 在初始化阶段跑标准 probe；`--fast-bulk-rw-proof` 在初始化阶段跑 bulk probe。

---

## 致谢

- [0xjohnny](https://x.com/0xjohnny)：开发了 ANE 内核漏洞利用。
- [@ecc521](https://x.com/ecc521)：基于 freed page 的 KASLR slide 解析。
- [forcequit](https://x.com/forcequitOS)：RemoteCall 相关工作。
- [Lzasn](https://github.com/Lzasn)：在 iPhone 15 Pro 上验证了 KRW 可用。
- [htrowii](https://x.com/htrowii)：帮助利用此漏洞的 ANE 研究。
- [weezerOSINT](https://x.com/weezerOSINT)：促成团队合作，并创建了用于高速逆向的 [Zword](https://github.com/sai2fast/zword)。

### 补充致谢

- [libgrabkernel2](https://github.com/alfiecg24/libgrabkernel2)（[Alfie CG](https://github.com/alfiecg24)）：精确构建 kernelcache 的下载。
- [XPF](https://github.com/opa334/XPF)：opa334。
- [darksword-kexploit-fun](https://github.com/wh1te4ever/darksword-kexploit-fun)：wh1te4ever。
- [Dopamine](https://github.com/opa334/Dopamine)：opa334。
- [libkrw](https://github.com/Siguza/libkrw)：Siguza。


---

## 许可证

Terminus 以 GNU General Public License 3.0 授权，对 [Dopamine](https://github.com/opa334/Dopamine) 以及任何由 Dopamine 派生的**开源、MIT 许可** fork 有例外。
