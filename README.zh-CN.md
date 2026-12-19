# Freefall · 简体中文说明

> 本文件是 Freefall 项目的简体中文使用说明。[English README](README.md) · [项目主页](https://github.com/walidboulanouar/freefall)

Freefall 是一个「语音 + 屏幕」智能体：你对着电脑说出想做的事，它一边听一边看屏幕，在你还没说完时就开始行动，并把简单的判断交给一个快速的决策模型，让大模型只负责规划。

- 支持 macOS（14 及以上、Apple 芯片）、Windows 和 Linux（后两者为预览版）
- 可接任意模型：OpenAI、Anthropic、Google Gemini、OpenRouter、DeepSeek，或你自己机器上运行的模型
- 开源，MIT 许可

## 中文能用吗

**能说中文。** Freefall 已支持把中文作为语音识别语言，使用 ISO 639-1 代码 `zh`：

```bash
freefall run --stt-language zh
```

或者写进配置文件 `~/.config/freefall/config.toml`：

```toml
stt_language = "zh"
```

重启 brain 后生效（若由 App 启动 brain，退出并重开 App）；也可以设置环境变量 `FREEFALL_STT_LANGUAGE=zh`。这个代码会传给语音转写服务，并告诉规划器按中文理解你说的话。不设置或留空则自动检测语言。

**需要注意**：软件界面文案和语音指令词目前仍是英文（英文 README 原文：commands stay English）。这份中文说明是为了让中文用户能顺利安装和使用，界面汉化尚未完成。

设备端模型方面：Canary（`canary:180m-flash`）只按 `en / fr / de / es` 选择语言，中文会沿用它自己的默认语言偏好；Parakeet（`parakeet:v3`）和 Whisper（`whisper:small` / `whisper:turbo`）会自行检测语言，中文可用。使用非英语时记得选多语言模型（不是 `.en` 结尾的）。

## 安装

一行命令（会先校验 SHA-256，不需要 sudo）：

```bash
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```

也可以从 [releases 页面](https://github.com/walidboulanouar/freefall/releases/latest) 下载 macOS 的 DMG、Windows 的 MSI 或 Linux 的 AppImage。Homebrew 尚未发布。

从源码构建（需要 Command Line Tools：`xcode-select --install`，以及 Python 3.11+ 或 uv）：

```bash
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app
open app/build/Freefall.app
```

**首次打开 DMG**：Freefall 还没有 Apple 开发者签名，macOS 会拦截第一次打开。把 App 拖进「应用程序」并打开一次，然后到「系统设置 › 隐私与安全性」点「仍要打开」（macOS 14 也可以右键 App 选「打开」）。一行命令安装方式会先校验 `SHA256SUMS` 再清除隔离属性，因此不需要这一步。

## 首次使用

App 会自己启动 brain。第一页的 **See it work first** 会用「向下滚动」做一次预演：不需要模型、密钥或权限，不截屏也不上传任何内容。之后的引导会要求三项权限、让你选模型并填入密钥（保存在登录钥匙串里）、明确告知会发送什么内容给谁，然后再跑一次**预演**：在真实屏幕上规划步骤并显示会点哪里，但不会真的点击。暂时没有密钥可以选 **Demo**，一个不需要密钥和网络的脚本模型。

## 更多

完整命令、模型清单与隐私说明见 [英文 README](README.md)。
