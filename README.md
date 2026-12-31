# Win7 应用商店独立云端（aohu20/win7-apps）

这是 Windows 7 独立云端版 **V2.11 应用商店** 的独立云端仓库，与主程序仓库 `aohu20/win7` 分离。

- `store.json`：应用商店清单（名称、分类、版本、大小、SHA256、下载路径）。
- `apps/*.w7app`：可下载应用包（ZIP，内含 `main.py` 与 `README.txt`）。

客户端从以下镜像读取清单与应用包：

- jsDelivr: `https://cdn.jsdelivr.net/gh/aohu20/win7-apps@main/...`
- GitHub Raw: `https://raw.githubusercontent.com/aohu20/win7-apps/main/...`
- ghfast 镜像: `https://ghfast.top/https://raw.githubusercontent.com/aohu20/win7-apps/main/...`

下载完成后客户端校验 SHA256，再解压安装到 `Win7存储点位/Win7_Sim/应用商店/<id>/`。当前收录 42 款应用 + 10 个 AI 模型（共 52 个条目）；每款应用配置唯一独立图标。最新新增「元素周期表」（ptable 独立图标，118 种元素、搜索/分类筛选、随机抽取与信息复制），字体预览器迭代到 1.1（字体收藏夹与“仅看收藏”、字体对照模式、修复示例文字预览不同步）；新应用与迭代应用包发布在 Release `apps-v8`。


## AI 模型（Release models-v1）

应用商店同时提供 10 个离线 AI 模型，托管在本仓库 Release `models-v1`：

- DistilBERT Base、DistilGPT-2、BERT 中文 Base、BERT 英文 Base、GPT-2 124M
- Whisper Small、FLAN-T5 Base、Qwen2.5 0.5B Instruct、Qwen2.5 Coder 0.5B、GPT-2 Medium 355M

模型以 `models/<model_id>.zip` 形式在 `store.json` 中登记（`kind: "model"`），客户端下载并校验 SHA256 后安装到 `Win7_Sim/模型/<model_id>`。
