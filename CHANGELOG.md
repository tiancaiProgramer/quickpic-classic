# 更新记录

版本格式为 `4.5.2-rN`：基础版本保持 4.5.2，`rN` 区分怀旧版的公开迭代。每次更新建立独立标签和 Release，保留旧版。

## [4.5.2-r10](https://github.com/tiancaiProgramer/quickpic-classic/releases/tag/v4.5.2-r10) · 2026-12-09

- 快传服务和直连发现注册就绪后，立即开始首次扫描。自动选择与直连优先均适用。
- 新增超级岛待机提示、发送和接收进度，使用同一条静默通知。
- 正式包沿用 r3 签名，内部安装编号为 99999235。

## [4.5.2-r7](https://github.com/tiancaiProgramer/quickpic-classic/releases/tag/v4.5.2-r7) · 2026-12-08

- 快传右上角新增「传输方式」。可选直连优先，或按批次总大小自动选路（64 MiB 为阈值）。
- 修复源文件无法读取时接收端出现空任务、混合批次漏发文件的问题。
- 沿用 r3 起的正式版签名，内部安装编号为 99999229。旧签名安装迁移步骤见本版发布说明。

## [4.5.2-r3](https://github.com/tiancaiProgramer/quickpic-classic/releases/tag/v4.5.2-r3) · 2026-12-08

内部安装编号为 99999219。正式版采用新签名，旧签名用户请先备份应用数据，再卸载旧版并安装 r3。共存版可以保留。

- 快传支持 Wi‑Fi 直连、按批次大小自动选路、进度显示和中断后的临时文件清理。详见[本版发布说明](https://github.com/tiancaiProgramer/quickpic-classic/releases/tag/v4.5.2-r3)。

## [4.5.2-r2](https://github.com/tiancaiProgramer/quickpic-classic/releases/tag/v4.5.2-r2) · 2026-10-28

内部安装编号：99999207。

- 修复进入图片页、操作栏显隐和返回列表时动画末尾的位移。
- 固定挖孔屏上的图片绘制区域，操作栏继续悬浮显示，按钮保留安全区。
- 先前启动渐变和快速重开逻辑保持不变。
- 修复测试包通过 49 项实机检查，用户复测确认；正式包仅调整版本标识。

## [4.5.2](https://github.com/tiancaiProgramer/quickpic-classic/releases/tag/v4.5.2) · 2026-10-21

内部安装编号：99999205。引入 r 编号前的公开版本，作为第 1 次公开迭代保留。

- 修复返回桌面、热启动和快速重开时透出的蓝色全屏图标。
- 黑色过渡仅作用于背景，保留标题、内容和按钮，再渐变恢复保存的透明度。
- 缩短缺少动画完成信号时快速返回的等待。
- 保留全局透明、快传/壁纸快捷入口、HEIC/HEIF、实况播放和侧栏修复。
