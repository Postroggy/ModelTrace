# ModelTrace

ModelTrace 是一个本地运行的主动模型归因工具。它通过三条独立的长整数生成挑战提取多视角输出指纹，在统一候选库中自动判断模型家族和具体版本，并对未收录的库外模型自动拒绝归因。

## ModelTrace Guard

本 Fork 的默认分支 `sqlite-guard` 提供 Codex 插件。新任务默认只读本机 SQLite 日志，不发送指纹 Prompt。需要深度检测时，在目标会话中说“为当前任务开启 ModelTrace 指纹探测”。探针会消耗推理额度。首次有效偏差会暂停任务，默认额外复测 2 次，全部不符才停工。指纹结果仅供参考。

### 首次安装或迁移

需要 Node.js 18+ 和支持插件市场及异步 Hook 的 Codex。以下流程在 macOS、Codex CLI 0.180.0 上验证。先运行 `codex plugin marketplace list --json` 查看 `modeltrace` 的来源，再决定执行哪一步。

- **新装或从本地目录迁移**：执行下方两条安装命令。原开发仓库保留，未推送的本地改动不会进入插件。
- **已使用这个 Fork 的默认分支**：直接看「日常升级」。Git 地址应为 `https://github.com/imbajin/ModelTrace.git`，且 `~/.codex/config.toml` 的 `[marketplaces.modeltrace]` 下没有固定的 `ref`。
- **之前固定了旧分支或使用其他 Git 源**：确认要切换后，先执行 `codex plugin marketplace remove modeltrace` 移除旧市场，再执行下方两条命令。保留插件和开发仓库，不用卸载插件。如果曾自定义市场更新策略，请记录并在迁移后核对。

```sh
codex plugin marketplace add imbajin/ModelTrace
codex plugin add modeltrace-guard@modeltrace
```

### 日常升级

> [!IMPORTANT]
> **升级改动了 Hook 代码，就需要重新信任。** 未受信任的 Hook 不会执行。请在 Codex 输入 `/hooks`，审阅 ModelTrace Guard，信任后新开会话，复制下方验收提示词实测。

确认市场来源和分支设置与上面一致后执行。成功后终端会提醒你检查信任状态。

```sh
codex plugin marketplace upgrade modeltrace && echo '请在 Codex 的 /hooks 中检查 ModelTrace Guard，再新开会话。'
```

本次实测中，升级市场同步刷新了已安装的插件。若下载超时，请重试。若升级成功后插件仍未安装或缓存未更新，再执行 `codex plugin add modeltrace-guard@modeltrace`。

### 验证安装和信任

1. **检查资源**。进入安装输出的 `Installed plugin root` 目录，运行 `node scripts/guard.mjs doctor`。默认缓存位于 `~/.codex/plugins/cache/modeltrace/modeltrace-guard/<版本号>/`。如有多个版本，请核对当前加载路径，避免使用通配符。预期 `assetsVerified` 为 `true`，0.1.8 包含 23 个模型。
2. **检查防护**。在 Codex 交互界面输入 `/hooks`，找到 ModelTrace Guard。首次安装或显示已修改、未信任时，请审阅并信任需要的 Hook。未受信任的 Hook 不会执行，资源校验通过也不代表防护已生效。已启用且仍受信任的项无须重复操作。
3. **新开会话**。更多用法见 [探测设置和命令](codex-plugin/modeltrace-guard/README.md#开启调整停止)。

Codex 0.180.0 同时检查 [Hook 声明](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/hooks/src/engine/discovery.rs#L917-L962) 和 [插件包内容](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/hooks/src/engine/plugin_fingerprint.rs)。只改仓库根目录的文档不会改变插件包。改动插件内的脚本、指纹库或说明文件都可能触发重新审阅。

### 信任后验收（复制到新会话）

```text
我已在 /hooks 审阅并信任 ModelTrace Guard。请在这个新会话实测防护是否生效，不要开启指纹探针或修改配置。
1. 用 Codex App Server 的 hooks/list 检查本插件的 8 个 Hook 是否已启用且受信任，确认实际加载路径。
2. 在该插件目录单独运行 node scripts/guard.mjs status，记录 observedWorkTools 和 lastWorkHookAt。然后单独执行一次 pwd，等待异步 Hook 完成，再次读取 status。确认工具计数增加、时间戳更新。不要手工调用 hook 模拟结果。
3. 用 node scripts/guard.mjs check-sqlite 检查当前会话的遥测。若没有对应记录、检查失败或 Hook 未触发，请明确标为未验证并给出原因。只汇报检查结果，不粘贴日志原文。
分别报告信任、实际触发、SQLite 检查三项结果。默认 enabled=false 只表示指纹探针关闭。
```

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
