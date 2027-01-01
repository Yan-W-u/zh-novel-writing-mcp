# zh-novel-writing-mcp

中文小说写作工具包的本地 MCP 服务。它接收文本，返回句长、标点、重复用词、台词和章节变化等数据。写作和审稿由你选择的模型完成。无需 DeepSeek 密钥，运行时没有第三方依赖。

## 启动

安装 Node.js 18 或以上版本，建议使用受支持的 LTS 版本。在终端运行

```sh
npx -y https://github.com/Yan-W-u/zh-novel-writing-mcp/releases/download/v0.3.0/zh-novel-writing-mcp-0.3.0.tgz
```

首次运行由 npx 从 GitHub Releases 获取固定版本，无需登录 npm 或配置 Git。服务通过标准输入输出（stdio）与客户端通信，终端安静等待输入是正常现象。按 Ctrl+C 可结束手动试跑。接入编辑器后，由客户端自动启动服务，无需单独开终端。

如果已安装 Git，也可以按 GitHub 标签启动。

```sh
npx -y "github:Yan-W-u/zh-novel-writing-mcp#v0.3.0"
```

## 接入 Codex

安装了 Codex CLI 的用户可以运行一次

```sh
codex mcp add ai-feel-checker -- npx -y https://github.com/Yan-W-u/zh-novel-writing-mcp/releases/download/v0.3.0/zh-novel-writing-mcp-0.3.0.tgz
```

也可在 Codex 的 MCP 设置里添加本地服务，或在用户目录的 .codex/config.toml 加入下方配置。三种方式任选一种。已经配置过 ai-feel-checker 的用户可继续用原有本地文件，或修改原条目，避免重复注册。

```toml
[mcp_servers.ai-feel-checker]
command = "npx"
args = ["-y", "https://github.com/Yan-W-u/zh-novel-writing-mcp/releases/download/v0.3.0/zh-novel-writing-mcp-0.3.0.tgz"]
```

Windows 如果客户端无法直接启动 npx，可将 command 改为 "cmd"，args 改为 ["/c", "npx.cmd", "-y", "https://github.com/Yan-W-u/zh-novel-writing-mcp/releases/download/v0.3.0/zh-novel-writing-mcp-0.3.0.tgz"]。版本号用于固定已验证的服务版本。

## 其他支持 stdio 的客户端

```json
{
  "mcpServers": {
    "ai-feel-checker": {
      "command": "npx",
      "args": ["-y", "https://github.com/Yan-W-u/zh-novel-writing-mcp/releases/download/v0.3.0/zh-novel-writing-mcp-0.3.0.tgz"]
    }
  }
}
```

## 试用

重新打开客户端，确认能列出 11 个工具。可以对助手说“请调用 extract_style_profile 分析‘风停了。灯还亮着。’，告诉我句数。”预期为两句，单篇结果仅供参考。

| 用途 | 工具 |
| --- | --- |
| 标点、句长、分句、高频词、对白 | check_punctuation、check_sentence_lengths、check_clause_lengths、scan_words、extract_dialogue |
| 样文基线、重复搭配、起笔和收束 | extract_style_profile、extract_phrases、analyze_openings、analyze_endings |
| 单稿对照、连续章节变化 | compare_style、detect_style_drift |

服务自身不联网、不保存输入。客户端和所用模型仍可能接收文字，请留意其数据设置。统计结果不能鉴定作者身份或证明文字由 AI 生成。

[工具参数和统计口径](https://github.com/Yan-W-u/zh-novel-writing-toolkit/blob/main/skills/author-voice-zh/references/tools.md) · [另行安装四个写作 Skill](https://github.com/Yan-W-u/zh-novel-writing-toolkit) · MIT
