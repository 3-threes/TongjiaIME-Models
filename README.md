# TongjiaIME-Models

同家输入法（Tongjia IME）官方离线模型仓库，与 CNB（`NTZ-333/TongjiaIME-Models`）和 GitHub（`3-threes/TongjiaIME-Models`）双端同步发布。

## 模型发布

所有离线模型包均通过 GitHub / CNB Releases（Tag：`models-v1`）分发，客户端下载时会自动校对 `updates/models.json` 中的文件体积与 SHA-256 哈希。

| 档位 | 模型名称 | 文件 | 许可协议 |
| :--- | :--- | :--- | :--- |
| 语音标准 | X-ASR-zh-en | `tongjia-voice-v1.zip` | Apache-2.0 / MIT |
| 语音高精度 | Qwen3-ASR-0.6B | `tongjia-qwen3-asr-0.6b-v1.zip` | Apache-2.0 |
| 键盘核心 | Silero VAD + 神经语言模型 | `tongjia-keyboard-v1.zip` | MIT / Apache-2.0 |
| 扩展语境 | TONS NNLM | `tongjia-tons-v1.zip` | Apache-2.0 |
