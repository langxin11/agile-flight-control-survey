# 高机动无人飞行器敏捷飞行控制技术综述

## 项目简介

本项目为《无人飞行器自主系统概论》研究生课程综述论文。论文基于《航空学报》LaTeX 模板编写，旨在综述高机动无人飞行器（UAV）在敏捷飞行控制领域的最新研究进展。

文章详细探讨了从传统的基于模型的控制方法（如微分平坦性、MPC）到前沿的基于学习的控制方法（如深度强化学习、模仿学习）的技术演进，并分析了 Sim-to-Real（虚实迁移）等关键挑战。

主要参考论文[Autonomous Drone Racing: A Survey](https://arxiv.org/html/2301.01755v4#:~:text=This%20survey%20covers%20the%20progression%20of%20autonomous%20drone,open%20questions%20to%20be%20faced%20in%20the%20future.)
感谢gemini3 Pro!!!
## 文件结构

* **`TempExample.tex`**: 论文主源文件，包含所有正文内容和公式。
* **`TempExample.bib`**: BibTeX 参考文献数据库，收录了约 45 篇核心文献（涵盖 Nature, Science Robotics, IEEE TRO 等顶级期刊会议）。
* **`aaas.cls`**: 《航空学报》排版格式类文件。
* **`TempExample.pdf`**: 编译生成的最终论文 PDF 文件。
* **`.gitignore`**: Git 忽略规则，用于过滤编译中间文件。

## 编译说明

本项目必须使用 **XeLaTeX** 引擎进行编译，以支持中文排版。

### 编译环境要求

* TeX Live 或 MiKTeX 发行版
* 系统需安装必要的字体（SimSun 宋体, SimHei 黑体, Times New Roman 等）

### 编译步骤

为了确保参考文献、目录和交叉引用正确生成，请严格按照以下顺序执行编译命令：

```bash
# 1. 首次编译，生成辅助文件
xelatex TempExample

# 2. 处理参考文献
bibtex TempExample

# 3. 再次编译，将参考文献插入文档
xelatex TempExample

# 4. 最后编译，修正引用编号和页码
xelatex TempExample
```

如果您使用 VS Code + LaTeX Workshop，请确保 Recipe 设置为 `xelatex -> bibtex -> xelatex -> xelatex`。

## 论文大纲

1. **引言**

   * 敏捷飞行的定义与应用场景
   * Agilicious, UZH-FPV 等开源平台与数据集
2. **高机动飞行建模**

   * 六自由度刚体动力学
   * 非线性空气动力学效应（高速阻力模型）
   * 执行器动态响应
3. **基于模型的控制方法**

   * 微分平坦性控制 (Differential Flatness)
   * 非线性模型预测控制 (NMPC)
   * 模型预测轮廓控制 (MPCC)
4. **基于学习的控制方法**

   * 模仿学习 (Imitation Learning)
   * 深度强化学习 (Deep Reinforcement Learning, e.g., Swift)
   * 残差学习与混合架构
5. **挑战与未来展望**

   * Sim-to-Real 虚实迁移难题
   * 感知受限下的状态估计 (VIO, Event Camera)

   ---
