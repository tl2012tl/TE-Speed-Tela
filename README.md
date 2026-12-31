# TE-Speed-Tela 加速内核

**TE-Speed-Tela** 是 **Tela 专属的加速内核**（基于 [sfumato-ai/tela](https://github.com/sfumato-ai/tela) 。

在保留官方 Tela 低显存流式推理优势的基础上，内置 **TE-Speed 4 / 6 / 8 / 20 步自适应保真加速引擎**，无需修改模型权重、**零额外显存占用**，在保持高保真画质与音画同步的前提下显著缩短 MiniMax-H3 视频生成耗时。

---

## 核心特性

- **全步数自适应保真加速**：内置 `4 步 / 6 步（含 Remake）/ 8 步 / 20 步` 精细调校策略，支持 `--te-speed on` 自动按当前步数匹配最优档位，采用头尾锚定层与音视频独立守卫，在保持画质清晰稳定的同时实现 DiT 采样阶段 **提速 25% ~ 30%**。
- **零额外显存开销**：保持与官方 Tela 一致的低显存运行特性，12GB / 16GB 显存显卡同样稳定可用。
- **单文件并存部署**：单个 `tela-te-speed.exe`，放进官方 Tela 的 `bin/` 目录即可直接运行，**不覆盖、不破坏原版 `tela.exe`**。
- **兼容官方生态**：支持全部官方 CLI 参数、`tela serve` HTTP 服务与 preset 配置，额外新增专属参数 `--te-speed`。

---

## 环境要求

- **操作系统**：Windows 10 / 11（64 位 `x86_64`）
- **显卡**：NVIDIA RTX 30 / 40 / 50 系列 GPU
- **驱动与底座**：需已安装支持 **CUDA 13** 的 NVIDIA 显卡驱动，以及官方 **`cu134`** 版本的 Tela 

---

## 使用方式

### 方式一：通过 TE 启动器一键安装与使用（推荐，零配置）

如果你不想手动配置环境或敲命令行，推荐使用 **ComfyUI TE 模式启动器**：

1. 打开 TE 启动器，切换至顶部 **「Tela」** 引擎页面；
   - 若本机尚未安装 Tela，直接点击 **「一键安装 Tela」**；
2. 点击 **「安装 / 升级 TE-Speed-Tela 加速内核」**，启动器会自动下载校验并并存部署到 `bin/tela-te-speed.exe`。
3. 打开 **TE-Speed-Tela 加速内核** 开关即可生效；
4. 点击 **「打开漫卷画布」** 即可免配对直连 **[漫卷（man.teynex.com）](https://man.teynex.com)** —— 集 API 与本地一体的一站式无限画布工作台，在画布中直接调用本机 MiniMax-H3（及 Qwen-Image 2.1 / Moss 等本地模型）。

---

### 方式二：官方 Tela 命令行独立使用

如果你已经安装了官方 `cu134` 版本的 Tela，也可以脱离启动器直接使用：

1. 从本仓库下载：
   - `tela-te-speed-windows-x86_64-cu134.zip`
   - （可选）对照 `SHA256SUMS.txt` 校验压缩包完整性
2. 解压出 `tela-te-speed.exe`，放入你本机已安装 Tela（`cu134` 版）的 `bin\` 目录中（与原版 `tela.exe` 同级目录）。
3. 调用 `tela-te-speed.exe` 时加上 `--te-speed on` 参数即可启用加速：


# 启动本地 HTTP 服务
.\tela-te-speed.exe serve --listen 127.0.0.1:8765 --allow-local-paths --spark on --te-speed on
```

#### 参数说明

| 参数写法 | 作用说明 |
| --- | --- |
| `--te-speed` / `--te-speed on` / `--te-speed auto` | **推荐**，根据当前采样总步数自动匹配 4 / 8 / 20 步最优策略 |
| `--te-speed standard` | 强制使用标准多步加速策略（适用于 16 ~ 30 步常规生成） |
| `--te-speed 8step` | 强制使用 8 步加速策略（配合 8 步加速 LoRA） |
| `--te-speed 4step` | 强制使用 4 步极速策略（配合 4 步加速 LoRA） |
| `--te-speed off` | 关闭 TE-Speed 加速 |


---


## 致谢与许可协议

- 本加速内核基于 **[sfumato-ai/tela](https://github.com/sfumato-ai/tela)** 扩展编译，在此向 Sfumato AI 团队致谢。

