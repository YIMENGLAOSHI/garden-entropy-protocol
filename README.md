# H1 忆阻器熵源/PUF 评估协议与判据（外协执行） · 千界花园（H 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-entropy-protocol/commits/main) · **千界花园 H1 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

把「不一致当资源」制度化为**公开评估协议**：对忆阻器熵源（NbO₂ 莫特振荡、Ag:SiO₂ 随机延迟）与 PUF 的随机性/稳定性/可提取熵给出判据模板与复算工具；**本仓不做测量，测量由合作方执行**。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利模板判定：可立模板 —— 「忆阻器熵源/PUF 的评估装置与判据」装置+方法类模板（突出评估装置与被测器件的电气互锁、判据阈值等技术特征）

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 忆阻器熵源/PUF 评估协议与判据（外协执行） |
| 所属体系 | 千界花园 H1 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 22 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `min_entropy.py` 最小熵简化估计器（频率估计 + 最长游程，取较小者） |
| `docs/` | 评估协议 v1、外协任务书、立项说明书、数据纪律、复用矩阵 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 自测（与 CI 一致）
python3 tools/min_entropy.py --selftest

# 对一段位流估熵（样本需 ≥1000 bit，不足时工具拒绝出结论）
python3 -c "print('01' * 600)" > /tmp/bits.txt
python3 tools/min_entropy.py --bits /tmp/bits.txt
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-vo2](https://github.com/YIMENGLAOSHI/garden-vo2) | 莫特材料同族 |
| [garden-qsafe-edge](https://github.com/YIMENGLAOSHI/garden-qsafe-edge) | QRNG 上游判据 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
