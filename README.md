# 动手学深度学习（PyTorch 版）

[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/downloads/)
[![License: MIT-0](https://img.shields.io/badge/License-MIT--0-yellow.svg)](https://opensource.org/license/mit-0)

本仓库是《动手学深度学习》（Dive into Deep Learning）**PyTorch 实现**的中文版学习笔记与代码实践。所有章节均以 Jupyter Notebook 形式组织，可直接运行、修改和实验。

> **原书在线阅读**：[zh.d2l.ai](https://zh.d2l.ai) | [d2l.ai](https://d2l.ai)  
> **配套课程**：[courses.d2l.ai/zh-v2](https://courses.d2l.ai/zh-v2/) —— 教学视频、课件和作业  
> **本仓库特点**：完整的章节编号体系，`00` 为前置章节（前言/安装/符号），正文从 `01` 开始，每章内小节按 `x.x` 编号。

---

## 目录

- [项目结构](#项目结构)
- [环境配置](#环境配置)
- [章节导航](#章节导航)
- [文件说明](#文件说明)
- [使用方式](#使用方式)
- [许可证](#许可证)

---

## 项目结构

```
.
├── README.md                          # 本文件，项目说明
├── index.ipynb                        # 全书总索引（Jupyter 入口页）
├── pixi.toml                          # Pixi 包管理器配置（依赖声明）
├── pixi.lock                          # Pixi 锁定文件（精确依赖版本）
├── setup.py                           # Python pip 安装脚本（安装 d2l 工具包）
├── d2l.bib                            # BibTeX 参考文献数据库
├── TERMINOLOGY.ipynb                  # 术语表（中英文对照）
├── hardware.ipynb                     # 硬件知识补充（第12章配套）
├── img/                               # 全书共享图片资源
│
├── 00-chapter_preface/                # 前言
├── 00-chapter_installation/           # 安装指南
├── 00-chapter_notation/               # 符号说明
│
├── 01-chapter_introduction/           # 1. 引言
├── 02-chapter_preliminaries/          # 2. 预备知识
├── 03-chapter_linear-networks/        # 3. 线性神经网络
├── 04-chapter_multilayer-perceptrons/ # 4. 多层感知机
├── 05-chapter_deep-learning-computation/      # 5. 深度学习计算
├── 06-chapter_convolutional-neural-networks/  # 6. 卷积神经网络
├── 07-chapter_convolutional-modern/           # 7. 现代卷积神经网络
├── 08-chapter_recurrent-neural-networks/      # 8. 循环神经网络
├── 09-chapter_recurrent-modern/               # 9. 现代循环神经网络
├── 10-chapter_attention-mechanisms/           # 10. 注意力机制
├── 11-chapter_optimization/                   # 11. 优化算法
├── 12-chapter_computational-performance/      # 12. 计算性能
├── 13-chapter_computer-vision/                # 13. 计算机视觉
├── 14-chapter_natural-language-processing-pretraining/  # 14. NLP：预训练
├── 15-chapter_natural-language-processing-applications/ # 15. NLP：应用
├── 16-chapter_appendix-tools-for-deep-learning/         # 16. 附录：深度学习工具
└── 17-chapter_references/             # 参考文献
```

---

## 环境配置

### 方式一：使用 Pixi（推荐）

本仓库使用 [Pixi](https://pixi.sh/) 作为包管理器，可自动创建隔离环境并安装依赖：

```bash
# 安装 pixi（如未安装）
curl -fsSL https://pixi.sh/install.sh | bash

# 进入项目目录，自动安装依赖
pixi install

# 启动 Jupyter
pixi run jupyter notebook
```

### 方式二：使用 pip

```bash
pip install -e .        # 安装 d2l 工具包
pip install torch       # 安装 PyTorch
jupyter notebook        # 启动 Jupyter
```

### 主要依赖

| 包 | 版本 | 用途 |
|---|---|---|
| Python | 3.11.* | 运行环境 |
| PyTorch | latest | 深度学习框架 |
| Jupyter | 1.0.0 | Notebook 交互环境 |
| NumPy | 1.21.5 | 数值计算 |
| Matplotlib | 3.5.1 | 绘图 |
| Pandas | 1.2.4 | 数据处理 |

---

## 章节导航

每章目录内，`00-index.ipynb` 为该章总览，其余文件按 `x.x-` 前缀排序。

| 章节 | 内容 | 小节数 | 本章入口 |
|---|---|---|---|
| **00** | 前言 / 安装 / 符号 | 3 | [Preface](00-chapter_preface/00-index.ipynb) / [Install](00-chapter_installation/00-index.ipynb) / [Notation](00-chapter_notation/00-index.ipynb) |
| **01** | 引言 | 1 | [01-chapter_introduction](01-chapter_introduction/00-index.ipynb) |
| **02** | 预备知识 | 7 (2.1~2.7) | [02-chapter_preliminaries](02-chapter_preliminaries/00-index.ipynb) |
| **03** | 线性神经网络 | 7 (3.1~3.7) | [03-chapter_linear-networks](03-chapter_linear-networks/00-index.ipynb) |
| **04** | 多层感知机 | 10 (4.1~4.10) | [04-chapter_multilayer-perceptrons](04-chapter_multilayer-perceptrons/00-index.ipynb) |
| **05** | 深度学习计算 | 6 (5.1~5.6) | [05-chapter_deep-learning-computation](05-chapter_deep-learning-computation/00-index.ipynb) |
| **06** | 卷积神经网络 | 6 (6.1~6.6) | [06-chapter_convolutional-neural-networks](06-chapter_convolutional-neural-networks/00-index.ipynb) |
| **07** | 现代卷积神经网络 | 7 (7.1~7.7) | [07-chapter_convolutional-modern](07-chapter_convolutional-modern/00-index.ipynb) |
| **08** | 循环神经网络 | 7 (8.1~8.7) | [08-chapter_recurrent-neural-networks](08-chapter_recurrent-neural-networks/00-index.ipynb) |
| **09** | 现代循环神经网络 | 8 (9.1~9.8) | [09-chapter_recurrent-modern](09-chapter_recurrent-modern/00-index.ipynb) |
| **10** | 注意力机制 | 7 (10.1~10.7) | [10-chapter_attention-mechanisms](10-chapter_attention-mechanisms/00-index.ipynb) |
| **11** | 优化算法 | 11 (11.1~11.11) | [11-chapter_optimization](11-chapter_optimization/00-index.ipynb) |
| **12** | 计算性能 | 6 (12.1~12.7，跳 12.4) | [12-chapter_computational-performance](12-chapter_computational-performance/00-index.ipynb) |
| **13** | 计算机视觉 | 14 (13.1~13.14) | [13-chapter_computer-vision](13-chapter_computer-vision/00-index.ipynb) |
| **14** | 自然语言处理：预训练 | 10 (14.1~14.10) | [14-chapter_natural-language-processing-pretraining](14-chapter_natural-language-processing-pretraining/00-index.ipynb) |
| **15** | 自然语言处理：应用 | 7 (15.1~15.7) | [15-chapter_natural-language-processing-applications](15-chapter_natural-language-processing-applications/00-index.ipynb) |
| **16** | 附录：深度学习工具 | 6 (16.1~16.6) | [16-chapter_appendix-tools-for-deep-learning](16-chapter_appendix-tools-for-deep-learning/00-index.ipynb) |
| **17** | 参考文献 | 1 | [17-chapter_references](17-chapter_references/00-zreferences.ipynb) |

---

## 文件说明

### 配置文件

| 文件 | 作用 |
|---|---|
| `pixi.toml` | Pixi 包管理器配置文件，声明项目依赖（conda-forge 渠道） |
| `pixi.lock` | Pixi 生成的锁定文件，记录每个依赖的精确版本和哈希，确保环境可复现 |
| `setup.py` | Python 标准安装脚本，将 `d2l` 工具包安装到当前环境，内含常用绘图/数据工具函数 |
| `.gitignore` | Git 忽略规则 |
| `.gitattributes` | Git 属性配置 |

### 文档文件

| 文件 | 作用 |
|---|---|
| `index.ipynb` | 全书总索引页，包含所有章节的入口链接，是阅读本书的起点 |
| `TERMINOLOGY.ipynb` | 术语表，汇总深度学习中英文术语对照 |
| `d2l.bib` | BibTeX 格式参考文献数据库，用于引用论文和资料 |
| `hardware.ipynb` | 硬件基础知识补充（与第12章计算性能配套） |

### 资源目录

| 目录 | 作用 |
|---|---|
| `img/` | 全书共享的图片资源，各章节的示意图、数据可视化图等均存放于此 |
| `00-chapter_*/` | 前置章节（非正文），包含前言、环境安装说明、符号约定 |
| `01~17-chapter_*/` | 正文章节，每章一个目录，内含 `00-index.ipynb` 及若干小节 Notebook |

---

## 使用方式

### 1. 从总索引进入

打开 `index.ipynb`，点击对应章节链接跳转。

### 2. 按章节顺序阅读

```bash
# 进入第一章
jupyter notebook 01-chapter_introduction/00-index.ipynb
```

### 3. 运行代码

每个 `.ipynb` 文件包含完整可执行代码。建议：
- 先通读 Markdown 说明
- 逐个 Cell 运行，观察输出
- 修改参数（如学习率、网络结构），重新运行以加深理解

---

## 相关资源与应用

### 官方资源
- **原书在线阅读**：[zh.d2l.ai](https://zh.d2l.ai) —— 完整的交互式教材
- **课程主页**：[courses.d2l.ai/zh-v2](https://courses.d2l.ai/zh-v2/) —— 配套教学视频、课件和作业
- **GitHub 仓库**：[github.com/d2l-ai/d2l-zh](https://github.com/d2l-ai/d2l-zh) —— 源码和讨论区
- **英文版**：[d2l.ai](https://d2l.ai) —— 原版英文教材

### 框架与工具
- **PyTorch**：[pytorch.org](https://pytorch.org/) —— 本仓库使用的深度学习框架
- **Jupyter**：[jupyter.org](https://jupyter.org/) —— Notebook 交互环境
- **Pixi**：[pixi.sh](https://pixi.sh/) —— 跨平台包管理器（本仓库推荐）

### 应用领域参考
- **计算机视觉**：[ImageNet](https://www.image-net.org/) / [COCO](https://cocodataset.org/) / [Kaggle CV](https://www.kaggle.com/competitions)
- **自然语言处理**：[Hugging Face](https://huggingface.co/) / [GLUE Benchmark](https://gluebenchmark.com/)
- **竞赛实践**：[Kaggle](https://www.kaggle.com/) —— 第4章（房价预测）、第13章（CIFAR-10、ImageNet Dogs）均有实战项目

---

## 许可证

本项目采用 [MIT-0](https://opensource.org/license/mit-0) 许可证，可自由使用、修改和分发。

原书《Dive into Deep Learning》版权归属原作者，中文版由 MXNet / PyTorch / TensorFlow / Paddle 社区共同维护。

---

**Happy Learning! 🚀**
