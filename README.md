# ModelTrace

ModelTrace 是一个本地运行的主动模型归因工具。它通过三条独立的长整数生成挑战提取多视角输出指纹，在统一候选库中自动判断模型家族和具体版本，并对未收录的库外模型自动拒绝归因。

## ModelTrace Guard

本 Fork 的 `feat/sqlite-guard` 分支提供 Codex 插件。新任务默认只读本机 SQLite 日志，不发送指纹 Prompt。需要深度检测时，在目标会话中说“为当前任务开启 ModelTrace 指纹探测”。探针会消耗推理额度。首次有效偏差会暂停任务，默认额外复测 2 次，全部不符才停工。指纹结果仅供参考。

### 首次安装或从本地源码迁移

需要 Node.js 18+ 和支持插件市场及异步 Hook 的 Codex。以下命令已在 macOS 的 Codex CLI 0.180.0 验证。若已有同名市场，先确认要将它切到这个 Fork。原开发仓库可以保留，未提交的改动不会进入插件。

```sh
codex plugin marketplace add imbajin/ModelTrace --ref feat/sqlite-guard
codex plugin add modeltrace-guard@modeltrace
```

### 日常升级

```sh
codex plugin marketplace upgrade modeltrace
codex plugin add modeltrace-guard@modeltrace
```

第一条刷新 Git 市场快照，第二条从快照安装插件。无需手动克隆、拉取或编译。若仍在使用上游或本地目录，请先执行上面的迁移命令。

### 验证安装和信任

1. 检查本机安装的资源（macOS / Linux 默认路径）。预期 `assetsVerified` 为 `true`。若缓存里有多个版本，请将 `*` 换成安装命令显示的版本。
   ```sh
   node ~/.codex/plugins/cache/modeltrace/modeltrace-guard/*/scripts/guard.mjs doctor
   ```
2. 在 Codex 交互界面输入 `/hooks`，查看 ModelTrace Guard。首次安装或显示已修改、未信任时，请审阅并信任需要的 Hook。已启用且仍受信任的项无须重复操作。资源校验通过不能证明 Hook 已获信任。
3. 新开会话加载插件。更多用法见 [探测设置和命令](codex-plugin/modeltrace-guard/README.md#开启调整停止)。

Codex 0.180.0 同时检查 Hook 声明与插件包内容。只改仓库根目录的文档不会改变插件包；改动插件内的脚本、指纹库或说明文件都可能触发重新审阅。建议把日常文档放在插件目录外。

## 运行

### Python 后端版

```powershell
python -m pip install -r requirements.txt
python start.py
```

页面地址为 `http://127.0.0.1:7860/`。

### 纯静态浏览器本地版（GitHub Pages）

`static/index.html` 是不依赖后端的手动测试版本，特征提取、归因计算和指纹库读取都在浏览器本地完成：

```powershell
python -m http.server 8080 -d static
```

## 使用

- **手动测试**：复制三条挑战，分别发送给同一个待测模型，再粘贴每次完整输出。
- **API 自动测试**：填写 Base URL、API Key、模型名及并发数（默认 `3`）。程序会自动尝试 OpenAI Chat Completions 与 Anthropic Messages 格式，以三份有效回答为目标并发完成归因。
- **指纹库管理**：可以新建指纹库，或通过 API 为现有指纹库添加模型指纹。

API Key 只用于当前页面发起请求，不写入磁盘。

### 如何理解“暂不归因”

默认平衡档要求最终首选的概率至少为 46%，同时至少是次选的 1.65 倍、未知来源的 1.40 倍。页面会列出每项的实际值和判定结果。

### 相邻版本的评分

所有候选共用原有的多模型评分和拒判规则。建库时按真实推理档位处理参考样本，保留同题、同档数据供基础算法学习版本差异。推理时只读取有效数字序列，用户无需提供档位或待测型号。没有单独重分配 Astra 两个版本的概率，也没有按覆盖率或近似平局追加复核。

当 GPT-6.2 Astra 与 GPT-6.3 Astra 交替排在第一时，请先确认同一模型和推理强度下的三条独立回答均已计入。向项目反馈时可以使用“复制诊断摘要”，并另附推理强度和客户端版本。摘要只包含候选、概率、判定条件和有效回答统计，不包含数字序列、接口地址或密钥。

用 `python tools/evaluate_astra.py --output astra_oof.json` 可在本地按环境分三折重建指纹库，分别评估保留和移除目标版本时的表现。评估使用已有参考数据，不调用模型服务或修改使用中的指纹库。

## 指纹库覆盖范围（2 大家族 · 23 个模型）

```text
gpt-5.4
gpt-5.5
gpt-5.6-sol
gpt-5.6-terra
gpt-5.6-luna
gpt-6-astra
gpt-6-sol
gpt-6-luna
gpt-6.1-sol
gpt-6.1-terra
gpt-6.2-astra
gpt-6.2-sol
gpt-6.3-astra
claude-haiku-4-5-20251001
claude-haiku-5-5
claude-sonnet-4-6
claude-sonnet-5
claude-sonnet-5-5
claude-opus-4-6
claude-opus-4-7
claude-opus-4-8
claude-opus-5
claude-opus-5-5
```

GPT 采集自官方订阅 Codex，Claude 采集自 [OAIPro](https://api.oaipro.com/)。

## 项目结构

```text
app.py                  Web 接口
v6_portable.py          双精度多视角特征提取与开集归因推理引擎
v6_builder.py           指纹库训练、校准与紧凑量化构建器
fingerprint.py          指纹归因入口与挑战生成
bank_builder.py         单库构建入口
challenge_suite.py      自动建库挑战套件
enrollment.py           API 调用与指纹采集
rebuild_unified_bank.py 重建统一全局库
data/                   参考数据与指纹库
static/                 纯静态页面与浏览器本地推理核心 (fingerprint-core.js)
templates/              页面模板
```

## 声明

测试结果仅供参考，并非判断模型的决定性证据。

若待测模型不在指纹库中或置信度不足，系统将拒绝归因。`gpt-6.1-sol` 与 `gpt-6-astra` 的输出分布非常接近，两者之间的分辨结果可能不准确（在高推理强度下尤为明显），请谨慎参考。Claude Code 的系统提示词会影响模型偏好，测试结果存在较大偏差，建议不要在 Claude Code 中测试。

## 致谢

感谢 [hanlinwenyuan/hlwy-ai-checker](https://github.com/hanlinwenyuan/hlwy-ai-checker)。该项目较早将语言模型的随机数字生成偏差用于第三方 API 渠道一致性检查，为 ModelTrace 提供了重要参考。

[LINUX DO](https://linux.do/)
