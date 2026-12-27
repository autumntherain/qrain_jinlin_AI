# qrain_jinlin_AI工程 · 体积与许可控制手册

> 适用项目：GitHub `autumntherain` · AlexNet 复现与改良（后续扩展为 6 篇论文合集）
> 目标：源码 + 文档 + **少量作者原创调试素材**，git 仓库 ≤ 10 MB；许可证为 Apache 2.0；**第三方论文原图、收集来的图片、数据集、权重不进仓库**（见第二节）。

---

## 一、体积预算表

| 内容 | 预算 | 存放位置 |
|---|---|---|
| 源码（Python / C++ / 脚本） | < 300 KB | git |
| 论文 docx（中英各 6 篇） | ≈ 600 KB | git |
| 手册与 Markdown 文档 | < 200 KB | git |
| **作者原创调试图片**（手绘 / 代码生成） | **≤ 2 MB，建议 ≤ 30 张** | `assets/original/`，随 git |
| 论文原图、网络收集图、第三方数据集图片 | **0（公开仓库内）** | 本地 `data/`（被忽略）或 Release / 外部合规渠道 |
| **预训练权重** | **0（仓库内）** | GitHub Release / 网盘 |
| **数据集** | **0（仓库内）** | 下载脚本 / 官方渠道 / 网盘 |

**结论**：权重、数据集、第三方大图三样挡在仓库外；只有少量原创小图随仓库，总体积仍可控制在 2–3 MB 内，10 MB 是安全垫。

---

## 二、素材策略：按来源分流，而不是一刀切

### 2.1 四类素材，区别对待

| 来源 | 能否进公开 git | 放哪 / 怎么做 |
|---|---|---|
| **本人手绘、拍摄、代码生成**，保留源文件与过程 | ✅ 可以 | `assets/original/`，登记到 `ASSETS_REGISTRY.md`，按 Apache 2.0 发布 |
| **明确开源协议的数据集 / 素材**（ImageNet、CIFAR 等） | ❌ 不直接传 | 本地 `data/`，按其原协议使用；仓库只放下载脚本与校验值，保留其 LICENSE/NOTICE |
| **AI 生成图** | ⚠️ 默认不进 | 生成工具的商用/再分发条款存在不确定性；仅本地调试，或确认条款后登记工具与日期再决定 |
| **网络下载、东拼西凑、来源不明** | ❌ 绝不进公开仓库，也不进 Release | 只留本地 `data/raw/`（已被 `.gitignore` 挡住），不公开分发 |

> 关键原则：**入库的每一张图都要能说清来源和授权。** 「如有雷同纯属巧合」不能替代合法来源；在公开声明里写「东拼西凑、可能和别人的图相同」反而会成为来源不清的不利自认。正确做法是把来源不明的图挡在仓库外，而不是用免责声明把它包装成可分发。

### 2.2 目录与命名

```text
assets/
└── original/            # 仅作者原创、可公开的小图
    ├── README.md        # 说明用途、授权、数量上限
    └── 224/             # 实际用于调试的小尺寸版本（短边 ≤ 256px）
data/                    # 本地数据集与收集素材，整体不入库（.gitignore 已挡）
└── raw/
```

- 文件名用小写英文、数字、下划线，如 `hand_drawn_cat_01.png`，不要用中文空格和「最终版2」。
- 每张入库图在 `ASSETS_REGISTRY.md` 登记：文件名、类型、创作方式、日期、授权依据。
- 保留手绘源文件（`.psd/.procreate/.svg` 等）或生成脚本，作为独立创作证据；源文件体积大时不入库，仅本地留存。

### 2.3 图片压缩（原创图入库前执行）

| 档位 | 用途 | 短边 | 质量 | 格式 |
|---|---|---|---|---|
| `doc` | 论文正文、Word 内嵌 | 512px | 80 | 保持 JPG/PNG（Word 不认 WebP） |
| `web` | README、网页预览 | 336px | 75 | 无透明通道转 WebP |
| `thumb` | 训练调试缩略图 | 224px | 72 | 转 WebP/JPG |

```bash
# 先体检（不改文件）
python tools/compress_assets.py assets/original

# 确认后压缩，覆盖前自动备份
python tools/compress_assets.py assets/original --apply --backup

# 只处理大于 20KB 的图
python tools/compress_assets.py assets/original --apply --min-kb 20
```

实测参考（2400×1800 彩色图）：`doc` 档 721 KB→85.5 KB（省 88.2%），`web` 档 715 KB→27.4 KB（省 96.2%）。默认 dry-run；带透明通道的 PNG 不会被转 JPEG；压缩后反而变大的自动跳过。

### 2.4 配套文件

- `ASSETS_POLICY.md`（中英双语）：对外说明仓库随附什么、不随附什么、第三方数据如何获取。
- `DISCLAIMER.md`（中英双语）：权属核实、Apache 许可边界、超范围使用责任与反敲诈报案声明；由 `ASSETS_POLICY.md` 链接引用。
- `ASSETS_REGISTRY.md`：原创素材来源与日期登记表。
- `assets/original/README.md`：一句话说明本目录仅为作者原创调试素材及授权。

README 中对应提示（按实际情况二选一，不要同时出现「零图片」和「有素材」两种说法）：

```markdown
> 仓库仅随附作者原创的少量调试图片（见 [ASSETS_POLICY.md](./ASSETS_POLICY.md)），
> 用于代码链路验证；大规模训练请自行准备合规数据集。论文原图不在仓库内，
> 请查阅原文链接。
```

---

## 三、体积守卫（CI / pre-commit）

```bash
# 默认：总量上限 10MB、单文件上限 2MB
python tools/check_repo_size.py .

# 给个别文件开口子（例如必须提交的小型演示权重）
python tools/check_repo_size.py . --max-file 2 --allow "*.onnx:30"
```

超限时退出码为 1（实测：超限=1，通过=0），可挂进 GitHub Actions：

```yaml
- name: Size guard
  run: python tools/check_repo_size.py . --max-total 10 --max-file 2
```

> 建议加一条素材目录检查：`assets/` 总量超过 2MB 或出现 `data/` 内文件被 `git add` 时，直接失败。

---

## 四、四个最容易踩的坑

1. **删了文件体积不减**：git 历史仍保留旧 blob。大清理需 `git filter-repo` 重写历史，或新建仓库推干净提交。
2. **docx 里嵌入 WebP 打不开**：Word 只认 JPEG / PNG / BMP / GIF，文档用图走 `doc` 档。
3. **数据集「先提交再删」**：一次几百 MB 就可能触发 GitHub 单文件 100MB 硬限制并永久留在历史。**`git init` 之前先放 `.gitignore`**。
4. **收集图误提交**：`data/` 已被忽略，但 `git add -f` 强制添加、或把图复制到 `assets/` 会绕过保护。提交前用 `git status` 核对暂存区，来源不明的图不进 `assets/`。

---

## 五、许可证与版权（Apache 2.0）

### 5.1 选型结论

本项目采用 **Apache License 2.0**：宽松可商用与闭源分发；自带专利授权与专利诉讼报复条款；要求标注修改点；企业接受度高。

### 5.2 必须齐备的三件套

| 文件 | 内容 | 要不要手改 |
|---|---|---|
| `LICENSE` | Apache 2.0 英文全文 | **不要改**，GitHub 新建仓库时自动生成即为标准 |
| `NOTICE` | 项目归属、来源与素材说明 | 需要写，见 5.3 |
| 源码头注释 | 版权行 + SPDX 标识 | 每个源码文件顶部加 |

> `LICENSE` 末尾的 `Copyright [yyyy] [name of copyright owner]` 是 Apache 官方示例模板，保持原样；真正替换为 2026 和 `autumntherain` 的位置是**你自己源码文件的头部**。

### 5.3 NOTICE 文件

```text
qrain_jinlin_AI Project
Copyright 2026 autumntherain

This project is an open-source reproduction and improvement implementation
of classic deep learning papers, including AlexNet, Transformer, BERT, Adam,
DQN, and RLVR.

Portions of this work reference original research papers and public
open-source implementations; their respective licenses are retained
where applicable.

The image files under assets/original/ are original works created by the
project author and are distributed under the Apache License 2.0.
Third-party datasets, collected images, paper figures, and model weights
are NOT distributed in this repository. See ASSETS_POLICY.md.

Licensed under the Apache License, Version 2.0.
```

### 5.4 源码文件头模板

Python：

```python
# Copyright 2026 autumntherain
# SPDX-License-Identifier: Apache-2.0
```

C++：

```cpp
// Copyright 2026 autumntherain
// SPDX-License-Identifier: Apache-2.0
```

Shell / 配置：

```bash
# Copyright 2026 autumntherain
# SPDX-License-Identifier: Apache-2.0
```

### 5.5 分发时的四条义务

1. 给接收者一份 `LICENSE` 副本；
2. 改过的文件显著标注「已修改」；
3. 保留源码中所有版权、专利、商标、归属声明；
4. 若仓库含 `NOTICE`，衍生作品也须带上其中归属声明。

### 5.6 与第三方代码的兼容性

| 引入的代码 | 能否并入 Apache 2.0 仓库 |
|---|---|
| MIT / BSD / ISC | ✅ 可以，保留原版权声明 |
| Apache 2.0 | ✅ 可以 |
| LGPL | ⚠️ 谨慎，动态链接可，静态需评估 |
| GPL / AGPL | ❌ 不兼容，不要合并进主仓库 |

### 5.7 文档与素材的许可边界

本仓库有三类内容，许可分别说明，避免混用：

- **代码**：Apache 2.0；
- **文字文档**（手册、笔记、译文）：随主许可 Apache 2.0 分发，不必再单独套 CC0/CC BY；
- **`assets/original/` 原创图片**：作者以 Apache 2.0 随仓库发布，并在 `ASSETS_POLICY.md` 与 `NOTICE` 中声明；第三方数据与收集图片不在分发范围内。

> 不要把 CC0 套在代码上。论文译文等若包含第三方原文，仅可用于学习交流，不应主张为完全自由可再分发；对外公开仓库以自己的代码、原创文档和原创素材为限。

---

## 六、发布形态建议

- **git 仓库**：源码 + 文档 + `assets/original/` 少量原创调试图（合计建议 ≤ 3MB）。
- **Release**：权重、较大的演示数据打包为 `weights.zip`、`demo_data.zip`，附 SHA256。
- **运行时**：`python scripts/download_assets.py` 作为资源获取入口（按项目实际脚本约定实现），从 Release / 官方渠道拉取并校验哈希。
- **本地数据**：收集的数据集与图片放 `data/`，不入库、不进 Release。

---

## 七、上线前检查清单

- [ ] `.gitignore` 已写好，`data/`、`*.pth`、`runs/` 已挡住；`git status` 确认无 `data/` 文件进入暂存区
- [ ] `.gitattributes` 已提交，二进制标 binary
- [ ] `assets/original/` 内每张图均为原创或有明确授权，且已登记 `ASSETS_REGISTRY.md`
- [ ] `assets/` 总量 ≤ 2MB，图片已按 `thumb/web` 档压缩
- [ ] 来源不明、网络收集的图片只在本地 `data/raw/`，未进仓库或 Release
- [ ] `ASSETS_POLICY.md`（中英双语）已放根目录，README 引用口径与实际一致
- [ ] `python tools/check_repo_size.py .` 返回 0
- [ ] `LICENSE` 为 GitHub 生成的 Apache 2.0 全文，未改动
- [ ] `NOTICE` 已写入 2026、`autumntherain` 与素材说明
- [ ] 所有源码文件顶部有 `Copyright 2026 autumntherain` + SPDX 行
- [ ] 改良版文件已在文件头或 README 标注「modified from original」
- [ ] README 末尾有 License 段落，指向 `LICENSE` 与 `NOTICE`

## License

This project is licensed under the Apache License 2.0.
See the [LICENSE](./LICENSE) and [NOTICE](./NOTICE) files for full license information.
