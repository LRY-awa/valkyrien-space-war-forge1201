# Valkyrien Space War · 0.6.18 个人构建（非官方）

> **NOTICE / 声明**
> 本仓库**与原作者无关**，不是官方版本，也**未获作者授权或背书**。
> 原 mod：**Valkyrien Space War**，作者 **super95shao (Shao)**。
> 本仓库只发布**编译好的 jar**，**不包含任何源码**，也不提供反编译产物。
> 所有原始代码、素材与商标权利归原作者所有。
>
> **This is an UNOFFICIAL, unaffiliated personal build.**
> Original mod: Valkyrien Space War by **super95shao (Shao)**. No source code is
> distributed here — only a compiled jar. All rights belong to the original author.
> Do not report bugs from this build to the original author.

---

## 这是什么

一个**纯 vibe coding** 的个人折腾构建：在自己的整合包里跑
Forge 1.20.1 + Valkyrien Skies 2.4.11 时，按自己需求改了飞控/稳定性相关行为。
代码基本是「跟 AI 一句一句聊出来、靠实测一轮轮修」的产物，
**没有任何工程保障、没有测试覆盖、不保证兼容性**，随时可能改、可能坏。

**不建议**任何人把它当正式版本使用；仅作个人存档与同好交流。

## 环境要求

| 项 | 要求 |
|---|---|
| Minecraft | **1.20.1** |
| 加载器 | **Forge 47.4.20+**（47.4.21 实测可用） |
| Valkyrien Skies | **2.4.11**（必须，物理后端） |
| Java | **17** |
| 客户端/服务端 | 客户端 + 服务端都装（否则座椅/飞控不同步） |

本构建面向的整合包环境还包含 Mekanism、Cosmic Horizons、Create 系附属等，
**但这些不是硬依赖**，缺了可能只是对应联动功能不生效。

## 文件

| 文件 | 说明 |
|---|---|
| `valkyrien_space_war-0.6.18.jar` | 唯一发布物 |
| 大小 | **5 320 117 字节** |
| MD5 | `6d5132469fcf6b07aa4462a89c60e2f0` |
| SHA-256 | `0e917d488418b472dc06ed06ed5de2638af093fc65c91d7d495fd9b16685fb56` |
| 构建时间 | 2026-12-15 21:06 (+08:00) |

下载后请自行校验哈希；不一致就别用。

## 与本仓库相关的改动（相对 0.6.18 原版）

只列行为层的，细节不展开：
- 高速飞行时区块/座位/碰撞的几处缓解（减少「被甩下」）
- 船厂坐标 → 世界坐标改全 double 计算（修亚格偏移被吞的问题）
- 三角查表越界崩溃修复（`Index 3600 out of bounds`）
- 飞控新增「对抗阻力」模式（`G` 键切换）：抵消空气阻力 + 阻尼归零，手感接近太空
- 移除个人实验留下的世界生成（`data/vssw/*` 的星际商人结构/生物群系修饰）与 Cosmic Horizons 加载检测提示（开模组不再提示、也不注册那个 feature）

> 这些改动是**按我自己的机器与整合包**调的，参数默认值未必适合你。

## 使用风险

- **先备份存档**。涉及物理与坐标的改动，出问题可能把船/存档搞坏；
- 单人与服务器需**两端同版本**，混用会导致状态不同步；
- 与其它改动过 VS 区块/物理层的 mod 同时安装**可能互相打架**，出问题请自己二分排查；
- **请勿**把本构建的 bug 报给原作者的 issue 区。

## 许可

本仓库不含源码，只分发编译产物，用于个人存档。
若原作者要求下架，我会立即删除。**禁止商用、禁止二次分发打包售卖。**
