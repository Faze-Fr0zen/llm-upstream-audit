# llm-upstream-audit

面向模型上游供应商的自动检测与数据分析平台仓库。

当前阶段：完成开源项目调研、仓库初始化与需求方案评审材料（v0.1）；业务代码尚未开始，评审通过后再落地到 `src/`。

- 远端仓库：<https://github.com/Faze-Fr0zen/llm-upstream-audit>
- 许可证：Apache-2.0（见 [LICENSE](./LICENSE)）

## 仓库结构

```text
.
├── LICENSE                     # Apache-2.0
├── README.md
├── .gitignore
├── docs/
│   ├── reference-repos.md      # 参考源码清单（固定 commit、许可证）
│   ├── research/
│   │   └── 2026-12-16-open-source-projects.md   # 六个开源项目调研报告
│   └── requirements-review/    # 需求方案评审材料（v0.1）
│       ├── README.md                           # 评审材料索引与打开方式
│       ├── requirements-review.md              # 需求方案评审稿
│       ├── feature-review.xlsx / .md           # 功能评审表（无勾选/意见栏）
│       └── prototype/                          # 只读离线原型（演示数据）
├── scripts/
│   ├── fetch-references.ps1    # 拉取第三方参考源码（Windows）
│   └── fetch-references.sh     # 拉取第三方参考源码（Linux/macOS）
├── src/                        # 真实业务代码（当前仅占位说明）
└── reference/                  # 第三方源码素材（本地只读，已被 .gitignore 排除）
```

## 源码素材与业务代码的边界

- `src/` 只放自研业务代码；后续按评审确定的技术栈和模块拆分再建立子目录。
- `reference/` 放第三方项目源码，**不进入版本库**，原因：
  - 多个第三方项目采用 AGPL / EE / MIT 等不同许可证，与本仓库 Apache-2.0 隔离，避免许可证混淆；
  - 体积大（其中包含完整 Git 历史与数据文件），且仅作为调研和实现参考；
  - 参考源码的用途是核对实现、算法与协议细节，不直接复制进业务代码。
- 参考源码的版本通过 commit 固定，记录在 [docs/reference-repos.md](./docs/reference-repos.md)。
- 新环境拉取参考源码：

```powershell
# Windows PowerShell
.\scripts\fetch-references.ps1
```

```bash
# Linux / macOS
bash scripts/fetch-references.sh
```

## 调研结论速览

六个项目不是同一类产品的替代品：

- **Veridrop**：协议 / 能力 / 合规检测最完整，但“加密签名验证”未真正验签，隐私声明、榜单与 Web 安全存在问题；
- **Dubias**：数字生成指纹统计归因最成熟、评估最透明；闭集概率，不覆盖协议与计费；
- **ModelTrace**：GPT/Claude 两家族归因 + Codex 守护插件；覆盖窄、缺独立评估；
- **LLMprobe-engine**：探针面广、单测多，但高级判定未接进 CLI，许可证/发布元数据混乱；
- **Langfuse**：AI 可观测性 / Evals / AI Gateway 平台，不是模型真伪检测器；MIT 核心 + EE 商业功能；
- **llm-latency-tracker**：公开边缘网络 TTFB 数据与弃用日历，不是推理延迟或真伪检测。

完整分析、证据位置和实跑验证见 [docs/research/2026-12-16-open-source-projects.md](./docs/research/2026-12-16-open-source-projects.md)。

## 需求方案评审材料（v0.1）

评审材料入口见 [docs/requirements-review/README.md](./docs/requirements-review/README.md)：

- **只读离线原型**：[docs/requirements-review/prototype/index.html](./docs/requirements-review/prototype/index.html)（浏览器直接打开，无外部依赖；所有数据为演示数据；**不含勾选/意见填写控件**）。
- **需求方案评审稿**：[docs/requirements-review/requirements-review.md](./docs/requirements-review/requirements-review.md)（Token 计费检测三套方法并列对照，待评审决策项不预设结论）。
- **功能评审表**：[docs/requirements-review/feature-review.xlsx](./docs/requirements-review/feature-review.xlsx)（42 项功能；**不设勾选栏、评审意见栏或签字栏**，评审意见由记录人线下手动记录）；另附 Markdown 镜像 [feature-review.md](./docs/requirements-review/feature-review.md)。
