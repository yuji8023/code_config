# OpenCode 配置文件

这是一个 OpenCode AI 助手的配置文件仓库，包含了自定义的 AI 提供商设置和工具权限配置。

## 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/yuji8023/code_config.git
cd code_config
```

### 2. 修改配置

编辑 `opencode.json` 文件，将所有 `baseURL` 字段中的 `http://address:port/v1` 替换为你的实际 API 地址：

```json
"baseURL": "http://your-actual-address:port/v1"
```

需要修改的位置：
- `provider.hajimi-openai.options.baseURL`
- `provider.hajimi-anthropic.options.baseURL`
- `provider.hajimi-gemini.options.baseURL`

### 3. 配置环境变量

配置 `CODE_API_KEY` 环境变量用于 API 认证。

#### macOS / Linux

在终端中执行：

```bash
export CODE_API_KEY="your-api-key-here"
```

为了永久保存，将上述命令添加到 `~/.bashrc` 或 `~/.zshrc` 文件中。

#### Windows

**方法一：命令行临时设置**
```cmd
set CODE_API_KEY=your-api-key-here
```

**方法二：永久设置（推荐）**
1. 右键"此电脑" → "属性" → "高级系统设置"
2. 点击"环境变量"
3. 在"用户变量"中点击"新建"
4. 变量名：`CODE_API_KEY`
5. 变量值：你的 API 密钥

### 4. 安装配置文件

将配置文件复制到 OpenCode 的配置目录：
请确认自己已经存在对应文件夹：`~/.config/opencode`

#### macOS / Linux

```bash
cp opencode.json ~/.config/opencode/opencode.json
```

#### Windows

```cmd
copy opencode.json %USERPROFILE%\.config\opencode\opencode.json
```

## 配置说明

此配置文件包含三个自定义 AI 提供商：

- **hajimi-openai**: OpenAI 兼容接口，支持 GPT-5 和 GPT-5.1 模型
- **hajimi-anthropic**: Anthropic 接口，支持 Claude Sonnet 4 模型
- **hajimi-gemini**: Google 接口，支持 Gemini 2.5 Flash 模型

## 工具权限

配置文件中已启用以下工具和权限：
- 文件操作：write, read, edit, glob, grep
- 命令执行：bash（需要确认）
- 网络访问：webfetch（允许）
- 技能调用：skill（允许）
