# Task 1｜在 WSL2 上部署第一个 SGLang 服务

2026-12-14 · [Zero to SGLang 课程 Part 0.2](https://github.com/datawhalechina/zero-to-sglang/blob/main/course-material/ch/part0/Part0-部署你的第一个SGLang服务.md)

## 实验环境

- 系统为 Windows + WSL2 Ubuntu 22.04，显卡为 NVIDIA RTX 4060 Laptop 8 GB。
- 驱动版本为 592.82，支持 CUDA 13.1。PyTorch 2.13.0+cu130 使用 CUDA 13.0 构建。
- Python 3.10，SGLang 0.5.21，模型为 Qwen/Qwen3-0.6B。

## 我是怎么验证服务的

在 Codex 协助下，我在 WSL2 的独立虚拟环境中部署了模型。考虑到显存只有 8 GB，启动时将静态显存比例设为 0.6，上下文长度设为 4096，关闭 CUDA Graph。服务只监听本机。

下面是激活虚拟环境、配置好 CUDA 库路径后的启动命令，在模型所在的上级目录执行。

~~~bash
python -m sglang.launch_server \
  --model-path "$PWD/model" --served-model-name Qwen/Qwen3-0.6B \
  --host 127.0.0.1 --port 30000 \
  --mem-fraction-static 0.6 --context-length 4096 \
  --max-running-requests 2 --disable-cuda-graph \
  --attention-backend triton --sampling-backend pytorch
~~~

等服务完成预热，在另一个终端里检查接口并发送请求。

~~~bash
curl -i http://127.0.0.1:30000/health
curl -s http://127.0.0.1:30000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Qwen/Qwen3-0.6B","messages":[{"role":"user","content":"用一句话介绍一下你自己。"}],"max_tokens":512,"chat_template_kwargs":{"enable_thinking":false}}'
~~~

实际日志摘录

~~~text
The server is fired up and ready to roll!
GET /health HTTP/1.1" 200 OK
POST /v1/chat/completions HTTP/1.1" 200 OK
~~~

模型的第一次回答是「我是一个AI助手，致力于帮助您解决问题和获取信息。」

## 我遇到的三个问题

1. 预热时找不到 CUDA 运行库。虚拟环境中已有带版本号的库，给它添加链接名并设置库搜索路径后，链接器就能找到它。
2. 服务显示就绪，第一次正式对话却中断了。日志显示 FlashInfer 采样模块编译时遇到 CUDA 编译器与头文件不匹配。保留 Triton 注意力，改用 PyTorch 采样后，对话请求成功。
3. 稍后我再次运行客户端，终端同时出现了 WSL 代理提示和下面的连接错误。

~~~text
httpx.ConnectError: [Errno 111] Connection refused
~~~

检查发现 30000 端口没有进程监听。重新启动服务，等健康检查返回 200，再问「什么是大模型推理？」，模型就能正常回答。整个过程没有修改代理设置。

​    4.之前验证后过一段时间想再次验证，却出现报错为Connection refused。后经询问ai才发现之前启动的 SGLang 服务已经停止，需要输入

```
wsl -d Ubuntu-22.04 --exec bash start.sh
```

来重新启动服务端，终端中结果截图如图所示

![image-20261214170514869](images/image-20261214170514869.png)

说明服务已正常启动，后续再运行如下程序判断服务是否启动

`curl.exe --noproxy "*" -i http://127.0.0.1:30000/health`

结果如下图

![image-20261214170818262](images/image-20261214170818262.png)

下面两图为发送请求后的回答

![image-20261214170908177](images/image-20261214170908177.png)

![image-20261214170925127](images/image-20261214170925127.png)

## 学到的排查顺序

现在我会分三步判断部署是否成功。先看端口有没有程序监听，再检查服务是否完成预热，最后发一次真实对话，确认能读到回答。尤其是第二个问题让我意识到，健康检查通过后仍有必要测试完整的生成过程。