# Zero-to-SGLang-notes
Zero to SGLang 学习笔记与实践记录

[课程中文目录](https://github.com/datawhalechina/zero-to-sglang/blob/main/README_zh.md)

## 学习进度

| 任务 | 笔记 | 实践代码 | 状态 |
| --- | --- | --- | --- |
| Task 1 | [在 WSL2 上部署第一个 SGLang 服务](Task01.md) | [Python 对话客户端](code/chat.py) | 已完成本地推理验证 |
| Task 2 | [推理入门](Task02.md) | — | 已整理笔记 |

## 运行对话示例

先按 [Task 1 笔记](Task01.md) 启动服务，等模型预热完成。在装有 openai 包的 Python 环境中，从仓库根目录执行以下命令。

~~~bash
python code/chat.py "什么是大模型推理？"
~~~

客户端向本机的 Qwen3-0.6B 服务发送问题。若连接被拒绝，先检查 30000 端口上的服务是否仍在运行。
