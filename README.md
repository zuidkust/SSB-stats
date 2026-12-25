# 海克斯大乱斗战队数据库（脱敏公开版）

本仓库存放战队 **9 位核心成员**（外号：`金银`、`桥门`、`当邓`、`王吉`、`弟必`、`施颠`、`地鼠`、`消逝`、`撇干`）的 **英雄联盟国服 · 海克斯大乱斗（`queueId = 2400`）** 历史对局数据。

所有英雄、海克斯强化、装备名称均已使用 **中国大陆国服官方中文译名**；所有对局 ID 与玩家 UUID 均已做**确定性匿名映射**（保持跨表关联与跨局追踪 100% 完整，但无法反查原始账号或官方战绩）。

---

## 数据概况

- **数据来源**：腾讯国服客户端 LCU + SGP `match-history-query` 汇总 9 位核心成员窗口并按对局合并互补
- **最新快照**：见 [DATASET_META.json](./DATASET_META.json)
  - 有效对局数：**3,674 场**（`2026-01-11` ~ `2026-12-25`）
  - 玩家记录：**36,740 行**（完整 10 人/局，保证己方 5 人分母精确可核验）
  - 海克斯明细：**142,918 行**
  - 出装明细：**239,499 行**
  - 核心成员两两组合：**36 对**
- **清洗口径**：
  - 仅保留 **`queueId = 2400`**（海克斯大乱斗）
  - 剔除时长 **`< 9 分钟`**（`gameDuration < 540` 秒）的对局
  - 剔除 **重开局**（`gameEndedInEarlySurrender = true`）

---

## 文件说明

| 文件 | 大小 | 粒度（1 行代表） | 说明 |
|---|---:|---|---|
| `aram_public.db` | ~75 MB | SQLite 单文件数据库 | 包含下列 5 张完整表及索引，可直接用 DB Browser / Python / DuckDB / Node 查询 |
| `csv/matches.csv` | ~0.6 MB | 1 场有效对局 | 开局时间、时长、版本、胜方、蓝/红方核心成员、`seen_in_players`、双方总输出/承伤/击杀/死亡 |
| `csv/participants.csv` | ~15 MB | 1 场 × 1 名玩家（完整 10 人） | 队伍、胜负、是否核心成员、外号、国服英雄名/称号/定位、K/D/A、伤害拆分、承伤/减伤/治疗护盾、金币、控制、己方 5 人分母及占比、装备与海克斯汇总 |
| `csv/participant_augments.csv` | ~18 MB | 1 场 × 1 人 × 1 个海克斯 | 槽位 1~6、海克斯 ID/中英文名/稀有度、`is_guest_of_honor`（荣耀嘉宾事件标记） |
| `csv/participant_items.csv` | ~19 MB | 1 场 × 1 人 × 1 格装备 | 槽位 0~6、`is_trinket`（饰品标记）、装备 ID、国服官方中文名、价格 |
| `csv/core_pair_stats.csv` | ~3 KB | 任意 2 位核心玩家组合 | 同队场次/胜场/胜率/净胜、纯双排（队内仅此 2 位核心成员）场次/胜率、分处对面互殴场次与胜率 |

> 所有 CSV 均采用 **UTF-8 with BOM** 编码，Windows Excel 双击打开不乱码。

---

## 脱敏说明

- `match_id` 已按时间顺序固定替换为 `m_0001`、`m_0002` ...
- `player_id` 已固定替换为 `core_01 ~ core_09`（核心成员）与 `anon_00001` ...（路人，同一路人跨局仍为同一编号）
- 不包含任何 Token、密码、原始 Riot ID、`tagLine`、真实 `puuid` 或真实官方 `match_id`。

## 特殊数据注记

- **荣耀嘉宾事件**：`participant_augments` 中 `augment_name_id` 以 `GoH_` 开头的记录已标注 `is_guest_of_honor = 1`（例如 `3176` `GoH_PentakillAug_Generic`，官方无显示名，标注为 `五杀嘉宾事件（无显示名）`）。统计普通海克斯偏好时建议加上 `WHERE is_guest_of_honor = 0`。
- **海克斯 `1424`**：国服官方译名即为 `？？？`（`ARAM_MissingPingAugment`）。

---

## 常用 SQL 查询示例（对 `aram_public.db`）

### 1. 查某位队员最常玩的前 10 个英雄及胜率
```sql
SELECT
  champion_name_cn AS 英雄,
  COUNT(*) AS 场次,
  SUM(win) AS 胜场,
  ROUND(AVG(win) * 100, 1) AS 胜率_pct,
  ROUND(AVG(kills), 1) AS K,
  ROUND(AVG(deaths), 1) AS D,
  ROUND(AVG(assists), 1) AS A,
  ROUND(AVG(dmg_share) * 100, 1) AS 场均输出占比_pct
FROM participants
WHERE player_nick = '金银'
GROUP BY champion_name_cn
ORDER BY 场次 DESC, 胜率_pct DESC
LIMIT 10;
```

### 2. 查某位队员最爱选的前 15 个海克斯（排除荣耀嘉宾事件）
```sql
SELECT
  augment_name_cn AS 海克斯,
  rarity AS 稀有度,
  COUNT(*) AS 选取次数,
  ROUND(AVG(win) * 100, 1) AS 胜率_pct
FROM participant_augments
WHERE player_nick = '王吉'
  AND is_guest_of_honor = 0
GROUP BY augment_name_cn, rarity
ORDER BY 选取次数 DESC
LIMIT 15;
```

### 3. 查谁和谁一起同队胜率最高 / 最低（至少同队 20 场）
```sql
SELECT
  player_a, player_b,
  same_team_games AS 同队场次,
  same_team_wins AS 胜场,
  ROUND(same_team_winrate * 100, 1) AS 同队胜率_pct,
  duo_only_games AS 纯双排场次,
  ROUND(duo_only_winrate * 100, 1) AS 纯双排胜率_pct
FROM core_pair_stats
WHERE same_team_games >= 20
ORDER BY same_team_winrate DESC;
```

### 4. 查某个英雄最常用的成装（价格 >= 2000）
```sql
SELECT
  item_name_cn AS 装备,
  COUNT(*) AS 次数,
  ROUND(AVG(win) * 100, 1) AS 胜率_pct
FROM participant_items
WHERE champion_name_cn = '伊泽瑞尔'
  AND is_trinket = 0
  AND item_price >= 2000
GROUP BY item_name_cn
ORDER BY 次数 DESC
LIMIT 10;
```

### 5. 查“撞见过最多次的同一位路人”
```sql
SELECT
  player_id,
  COUNT(DISTINCT match_id) AS 相遇场次,
  MIN(game_date) AS 首次相遇,
  MAX(game_date) AS 最近相遇
FROM participants p
JOIN matches m ON m.match_id = p.match_id
WHERE p.is_core_player = 0
GROUP BY player_id
HAVING 相遇场次 >= 5
ORDER BY 相遇场次 DESC
LIMIT 20;
```
