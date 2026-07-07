# 04 项目环境部署指南
## 4.1 基础运行环境
Python 版本：3.9
深度学习框架：PyTorch 1.13
硬件要求：支持CUDA显卡（推荐显存≥8G），CPU可运行但训练速度极慢

## 4.2 核心依赖库
生物序列处理：Biopython
数据处理：pandas、numpy
可视化：matplotlib
模型工具：torchmetrics、diffusion相关工具包

## 4.3 完整安装流程（后续补充）
1. 创建独立虚拟环境
2. 安装PyTorch匹配CUDA版本
3. 批量安装项目所需第三方依赖
4. 数据集路径配置、项目运行测试