# sngyai/Sequoia-X

- 来源: GitHub
- 关键词: akshare
- 链接: https://github.com/sngyai/Sequoia-X
- 描述: A股自动选股系统 — 多种技术形态自动扫描，收盘后自动运行并推送飞书
- 语言: Python
- ⭐ 9187
- 最后推送: 2026-12-08

## README 摘要

Sequoia-X: 王者回归 | The King Returns

 A 股量化选股系统 V2 | A-Share Quantitative Stock Selection System V2

---

 简介 | Introduction

Sequoia-X V2 是面向 A 股市场的量化选股系统，基于现代 Python 工程化标准从零重构。
系统以 OOP 架构、向量化计算和增量数据更新为核心设计原则，每日收盘后自动选股并推送至飞书群。

系统默认从 TickFlow 免费服务获取 A 股日 K，历史和增量行情保存在本地 SQLite。也可以选择 BaoStock、AkShare 或 Tushare Pro，并自行配置备用顺序。

---

 运行模式

bash
python main.py                                       更新行情、选股并推送
python main.py --backfill                            回填主源历史，默认 TickFlow
python main.py --backfill --data-provider baostock   回填 BaoStock 历史
python main.py --sync-only --data-provider baostock  仅更新 BaoStock 数据库


---

 内置策略 | Strategies

| 策略 | 说明 |
|---|---|
| TurtleTrade | 海龟突破：20日新高 + 成交额过亿 + 阳线防诱多，按流通市值排序 |
| MaVolume | 均线+放量突破 |
| HighTightFlag | 高而窄的旗形整理突破 |
| LimitUpShakeout | 涨停洗盘回踩
