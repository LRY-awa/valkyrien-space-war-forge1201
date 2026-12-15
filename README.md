# Valkyrien Space War 0.6.18 · 个人构建

这是我自己编译的一个版本，跟原作者没有关系，也没有得到授权或背书。原 mod 叫 Valkyrien Space War，作者是 super95shao（Shao），代码、素材和商标都归他。这里只放编译好的 jar，没有源码，也没有反编译出来的东西。这个构建里的问题请别报给原作者。

> For English readers: this is an unofficial personal build of Valkyrien Space War by super95shao (Shao). Not affiliated with or endorsed by the author. Only a compiled jar is distributed here, no source code. Please don't send bugs from this build to the original author.

## 这是什么

我在自己的整合包里跑 Forge 1.20.1 + Valkyrien Skies 2.4.11，飞控和稳定性有几处用着别扭，就自己动手改了。写的过程基本是和 AI 一句一句聊出来的，改完进游戏实测，不对再改，前后磨了几轮。

所以别对它期望太高：没有测试，没考虑过兼容性，参数是照着我这台机器调的，以后想到什么还会继续动。想长期玩，还是用官方版本；这个仓库更像给自己留的存档，顺手放出来给同好看看。

## 跑起来需要什么

- Minecraft 1.20.1
- Forge 47.4.20 或更高（我在 47.4.21 上测的）
- Valkyrien Skies 2.4.11，必须装，物理部分是它管的
- Java 17
- 客户端和服务端都装，只装一边会让座椅和飞控不同步

我用的整合包里还有 Mekanism、Cosmic Horizons 和几个 Create 附属，但这些不是必须的，缺了最多是相应的联动功能用不上。

## 下载

仓库里只有一个文件，`valkyrien_space_war-0.6.18.jar`，5320117 字节，构建于 2026-12-15 21:06（+08:00）。

- MD5：`6d5132469fcf6b07aa4462a89c60e2f0`
- SHA-256：`0e917d488418b472dc06ed06ed5de2638af093fc65c91d7d495fd9b16685fb56`

下完对一下哈希，对不上就别装了。

## 改了什么

跟 0.6.18 原版比，上手能感觉到的是这些：

- 高速飞行时区块、座椅和碰撞容易出岔子，被甩下船的情况少了一些
- 船厂坐标转世界坐标改成全程用 double，之前亚格级别的偏移会被吞掉，现在正常了
- 修了一个查表越界的崩溃（`Index 3600 out of bounds`）
- 飞控多了一个「对抗阻力」模式，按 `G` 切换，开了之后空气阻力和阻尼都归零，手感接近太空
- 去掉了我自己实验时留下的世界生成内容（`data/vssw/*` 里的星际商人结构和生物群系修饰），也去掉了 Cosmic Horizons 的加载提示，现在开游戏不再弹那句提示，对应 feature 也不注册了

这些默认值是照着我的机器和整合包定的，你那边可能得自己再调。

## 可能会出的问题

- 先备份存档。改的是物理和坐标，出岔子可能把船或者存档弄坏。
- 单人和服务器要装同一个版本，混着用会状态不同步。
- 如果还装过别的改 VS 区块或物理层的 mod，可能会打架，出了问题就二分排查。
- 别把这个构建的 bug 报给原作者。

## 许可

仓库里没有源码，只放编译产物，用于个人存档。禁止商用，也别打包拿去卖。如果原作者觉得不合适让我下架，我会删掉。
