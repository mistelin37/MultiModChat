# MultiModChat

> 一个基于 ComfyUI 的图文双模态聊天工作流

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 功能

分析用户输入内容，自动判断是对话请求还是生图请求，并给出对应回复

## 快速开始

### 前置条件

- 已安装 ComfyUI（推荐最新版）
- NVIDIA 显卡，显存 ≥ 6GB

### 1. 下载工作流

将 `workflows/chat_workflow.json`（标准格式）放入 ComfyUI 的 `user/default/workflows/` 目录。

> 如果你熟悉 API 格式，也可以使用 `workflows/chat_workflow_api.json`

### 2.安装自定义节点

本项目仅依赖 **ComfyUI-Custom-Scripts** 中的文件读写节点（Load Text / Save Text）。

### 安装方法

**方法一（推荐）：通过 ComfyUI Manager 安装**

1. 点击 ComfyUI 界面中的 `Manager` 按钮
2. 选择 `Custom Nodes Manager`
3. 搜索 `ComfyUI-Custom-Scripts`
4. 点击 Install，然后重启 ComfyUI

**方法二：手动克隆安装**

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/pythongosssss/ComfyUI-Custom-Scripts.git
# 重启 ComfyUI
```

## 模型依赖

> 本工作流的大语言模型部分基于 Qwen 官方提示词生成器修改，**仅支持 Qwen 架构的模型**，与其他架构（如 Llama、Gemma、DeepSeek 等）不兼容。

### **1. 大语言模型（必需）**

| 属性               | 说明                              |
| ------------------ | --------------------------------- |
| **文件名**   | `qwen_3_4b-fp8.safetensors`     |
| **基础模型** | 阿里通义实验室 Qwen3-4B           |
| **架构要求** | 必须是 Qwen 架构                  |
| **推荐格式** | FP8 量化版                        |
| **放置路径** | `ComfyUI/models/text_encoders/` |

**获取方式**：Civitai / HuggingFace / hf-mirror.com 搜索 `qwen3-4b-fp8`

### **2. 图像生成模型（必需）**

| 属性               | 说明                                     |
| ------------------ | ---------------------------------------- |
| **文件名**   | `z-image-turbo-fp8-e4m3fn.safetensors` |
| **基础模型** | 阿里通义实验室 Z-Image-Turbo             |
| **量化作者** | T5B                                      |
| **文件大小** | 约 6GB                                   |
| **显存需求** | 约 5.5-8GB                               |
| **放置路径** | `ComfyUI/models/checkpoints/`          |

**获取方式**：RunningHub / LiblibAI / HuggingFace 搜索 `Z-Image-Turbo-FP8`

### **3. VAE** **模型（必需）**

| 属性               | 说明                                    |
| ------------------ | --------------------------------------- |
| **文件名**   | `diffusion_pytorch_model.safetensors` |
| **模型类型** | VAE（变分自编码器）                     |
| **用途**     | 将潜在空间解码为像素图像                |
| **来源**     | Stability AI（SD1.5 官方配套）          |
| **放置路径** | `ComfyUI/models/vae/`                 |

**获取方式**：HuggingFace `stabilityai/sd-vae-ft-mse`

## **工作流说明**

![workflow_screenshot](./image/workflow_screenshot.png)

左侧输入节点用于填写用户请求

下方LLMchat节点的文本框用于输入大语言模型的提示词，file变量为对话历史存储文件名，路径为 `ComfyUI/output/`

右侧图片输出和文字输出节点用于展示输出，其中图片输出节点仅供预览，请注意手动保存需要的图片

## 已知问题

### 1. 爆显存后输入被错误保存

**现象**：出现爆显存错误后，本次输入被写入了对话历史记录，但模型实际没有输出。

**临时解决方案**：

- **方法一**：清空当前输入框，重新运行一次（模型会根据之前保存的输入回复）
- **方法二**：打开 `ComfyUI/output/` 目录下的历史记录文件，手动删除最后一行

**原因**：保存历史记录的节点在 LLM 输出之前就执行了。后续版本会优化执行顺序。

### 2. 模型兼容性

- LLM 部分**仅支持 Qwen 架构**模型，其他架构会报错

**原因**：LLM是由qwen官方提示词生成器工作流修改的，后续会调整为大模型节点。

### 3. 图片保存

- 右侧图片输出节点仅用于预览，需要手动保存

**原因**：工作流在没有生图请求时生成空图片，每次保存会产生大量垃圾文件，后续会优化执行逻辑。

### 4. 连续生图请求可能混淆

**现象**：历史记录中有连续多次生图请求时，模型可能混淆每次的具体需求（比如把上一次的图片要求用在下一次）。

**临时解决方案**：

- 每次生图前备份历史文件后，删除对话历史

**原因**：工作流对多轮生图上下文的区分能力有限。后续版本会优化。
