# Beremiz 源码与 Loongnix 安装包

Beremiz 是遵循 IEC 61131-3 的开源机器自动化 IDE（GPLv2+），含 Python 参考运行时（LGPLv2+）。
本仓库存放适配 **Loongnix Server 23.3 / loongarch64** 的源码包与可安装 RPM。

- 上游项目：[beremiz/beremiz](https://github.com/beremiz/beremiz)（本仓库基于 tag v1.6.2）
- 本仓库聚焦：Beremiz 主程序源码 + Loongnix 原生 RPM 安装包
- 配套组件见独立仓库：`tsuibin/matiec`（IEC 编译器）、`tsuibin/wxPython`（GUI 库）

## 文件

- `beremiz-1.6.2.tar.gz` — 上游源码（tag v1.6.2，未改动）
- `beremiz-1.6.2-1.lns23.loongarch64.rpm` — Loongnix Server loongarch64 原生安装包
- `SHA256SUMS` — 上述文件校验和
- `docs/` — 构建报告
- `scripts/` — 复现构建脚本

## 校验与安装

```bash
sha256sum -c SHA256SUMS
sudo dnf install ./beremiz-1.6.2-1.lns23.loongarch64.rpm
```

RPM 内含 Beremiz IDE、CLI、无头运行时服务，以及随包附带的 Python 依赖与 wxPython。
系统依赖由 dnf 从 Loongnix 源补齐。用法见 `tsuibin/beremiz-loongnix` 的 README。

## 从源码构建

见 `docs/BUILD-REPORT.md`。Beremiz 本体为纯 Python，构建工作主要在依赖：
wxPython/wxWidgets（见 `tsuibin/wxPython`）、MatiEC（见 `tsuibin/matiec`）、
以及 erpc/nevow/autobahn 等 Python 模块。Beremiz 源码无需修改即可在 loongarch64 运行。

已知限制：无头运行时的导入路径仍引用 wx，服务器上建议配 Xvfb；未在真实 PLC 硬件做 I/O 实测。
