# 智能徒步规划技能 (Hiking Planner)

[中文](#中文说明) · [English](#english)

---

## 中文说明

[![License: MIT + NO CLAUDE](https://img.shields.io/badge/License-MIT%20%2B%20NO%20CLAUDE-red.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Skill-blue)](https://openclaw.ai)

> 智能徒步规划专家，根据用户级别、路况偏好、天数、日期，提供全国范围内的路线推荐、行程规划、天气预报、智能装备清单、证件办理指南、安全预警及网络攻略整合。

## 功能特性

- **智能路线匹配**：根据级别、偏好、天数推荐2-3条备选路线
- **详细行程规划**：每日行程、距离、爬升、营地/住宿推荐
- **精准天气预报**：全程天气趋势、气温、降水、风力
- **智能装备清单**：根据天气、海拔、天数自动计算
- **证件办理指南**：边防证、景区门票、保险等详细清单
- **安全预警系统**：高反、失温、野生动物等风险提示
- **民俗禁忌提示**：当地宗教信仰、礼仪、环保要求
- **网络攻略整合**：两步路、8264、马蜂窝等平台资源

## 适用场景

- 徒步行前规划
- 路线选择决策
- 装备准备清单
- 安全风险评估
- 费用预算估算

## 数据来源

- 两步路（轨迹、海拔图、路况评价）
- 六只脚（备选轨迹）
- 8264户外论坛（详细攻略）
- 马蜂窝（游记、费用参考）
- 小红书（最新路况、实拍照片）

## 安装方法

### 方法一：通过 ClawHub 安装（推荐）

```bash
openclaw skills install hiking-planner
```

### 方法二：手动安装

1. 克隆本仓库到本地技能目录：
```bash
cd ~/.openclaw/workspace/skills
git clone https://github.com/TimCheung-jx/hiking-planner.git
```

2. 重启 OpenClaw 或刷新技能列表

## 使用方法

安装后，提供徒步需求即可生成完整规划：

```
用户：计划5月下旬去川西徒步，高手级别，5天左右，偏好高原山地

Alita：根据您的需求，推荐以下路线：

【主推荐】贡嘎环线
- 距离：约70公里 / 5天 / 最高海拔4900m
- 特色：蜀山之王、冰川、温泉、云海
- 适合理由：符合您的高手级别和高原偏好
...

【行程规划】
D1：成都→康定→老榆林→格西草原营地...
...

【天气预报】
5月下旬贡嘎地区：白天15-20℃，夜间0-5℃...
...

【装备清单】
穿着系统：冲锋衣、羽绒服（充绒量200g+）、...
...
```

## 输入参数

### 必填项

| 参数 | 选项 | 说明 |
|------|------|------|
| **级别** | 小白/菜鸟/高手/王者 | 徒步经验水平 |
| **路况偏好** | 海边/高原/山地/雪山/森林/沙漠/草原 | 地形类型 |
| **天数** | 1-30天 | 在途天数 |
| **日期** | 具体日期 | 用于天气查询和季节评估 |
| **地区** | 全国范围 | 如川西、云南、西藏、新疆等 |

### 选填项

| 参数 | 说明 |
|------|------|
| **距离** | 大概公里数 |
| **已有路线** | 如有具体路线名称，直接分析 |
| **人数** | 用于装备和食物计算 |
| **预算** | 经济型/舒适型/豪华型 |
| **特殊需求** | 如不看日出、不露营、必去某景点等 |

## 级别定义

| 级别 | 定义 | 推荐路线特征 |
|------|------|-------------|
| **小白** | 首次徒步或经验<3次 | 1天短线、海拔<2000m、成熟景区 |
| **菜鸟** | 有3-10次徒步经验 | 2-3天、海拔<3000m、有明确路迹 |
| **高手** | 有10次以上经验，熟悉露营 | 3-7天、海拔<4500m、部分野路 |
| **王者** | 有长线高海拔经验 | 7天+、海拔4500m+、无人区 |

## 输出模块

### 1. 路线推荐
- 2-3条备选路线
- 每条包含：名称、地区、距离、爬升、难度、特色
- 标注适配性说明

### 2. 行程规划
- 每日详细行程
- 起点→途经点→终点
- 海拔变化图
- 营地/住宿推荐

### 3. 天气预报
- 全程天气趋势
- 每日气温（最高/最低/体感）
- 降水概率、风力等级
- 特殊天气预警

### 4. 智能装备清单
根据天气、海拔、天数自动计算：
- 穿着系统（冲锋衣、保暖层等）
- 装备系统（背包、登山杖等）
- 睡眠系统（帐篷、睡袋等）
- 餐饮系统（路餐、用水量等）
- 安全装备（急救包、救生毯等）
- 电子设备（充电宝、对讲机等）

### 5. 证件与门票
- 必备证件（身份证、边防证等）
- 景区门票价格、购买渠道、预约要求
- 户外保险推荐

### 6. 向导与团队建议
- 是否需要向导的判断
- 向导配置建议
- 费用参考

### 7. 重装 vs 轻装建议
- 重装适用场景与优缺点
- 轻装适用场景与优缺点
- 具体路线推荐方案

### 8. 安全预警
- 高反风险（海拔3000m+）
- 失温风险（低温+降水）
- 野生动物防范
- 危险路段提示
- 紧急下撤点

### 9. 民俗与禁忌
- 宗教信仰
- 进入寺庙/民居礼仪
- 环保要求（LNT原则）
- 当地习俗

### 10. 网络攻略整合
提供各平台搜索关键词和获取方式：
- 两步路：轨迹下载
- 8264：详细攻略
- 马蜂窝：游记参考
- 小红书：最新路况

### 11. 费用预算
- 交通、住宿、餐饮、向导、马帮费用
- 经济型/舒适型/豪华型三档预算

## 全国覆盖路线

| 地区 | 代表路线 |
|:---|:---|
| **川西** | 贡嘎环线、长穿毕、七藏沟、洛克线、稻城亚丁 |
| **云南** | 雨崩、虎跳峡、梅里转山 |
| **西藏** | 珠峰东坡、希夏邦马、冈仁波齐 |
| **新疆** | 狼塔、乌孙古道、博格达 |
| **西北** | 腾格里沙漠、巴丹吉林 |
| **华北** | 太行山、五台山、坝上草原 |
| **华东** | 武功山、徽杭古道、雁荡山 |
| **华南** | 香港麦理浩径、深圳东西冲 |
| **华中** | 神农架、张家界、武当山 |
| **东北** | 大兴安岭、长白山 |
| **西南** | 贵州黔东南、广西阳朔 |

## 智能计算功能

### 用水量计算
```
基础用水量：2L/人/天
高温加成（>30℃）：+0.5L/人/天
高海拔加成（>3000m）：+0.5L/人/天
长线保险：+1L备用
```

### 背包容量推荐
- 1-2天：20-30L
- 3-5天：40-50L
- 5天以上：60L+

### 睡袋温标推荐
按最低温度-5℃选择

## 示例

**需求**：高手级别，5天，川西，高原山地偏好，5月下旬

**输出**：
```
【主推荐】贡嘎环线
- 距离：约70公里 / 5天 / 最高海拔4900m
- 特色：蜀山之王、冰川、温泉、云海
- 适合理由：经典高原长线，景观丰富，符合高手级别

【行程规划】
D1：成都→康定→老榆林→格西草原营地（3400m）
D2：格西草原→上日乌且营地（4350m）
D3：上日乌且→日乌且垭口（4900m）→莫溪沟营地（4100m）
D4：莫溪沟→贡嘎寺→子梅村（3300m）
D5：子梅村→巴望海→草科→成都

【天气预报】
5月下旬贡嘎地区：
- 白天：15-20℃，晴天为主
- 夜间：0-5℃，需保暖
- 降水概率：20%
...

【装备清单】
穿着系统：
- 硬壳冲锋衣（防风防水）
- 羽绒服（充绒量200g+，应对-5℃）
- 速干内衣×2
...

【安全预警】
⚠️ 高反风险：日乌且垭口4900m，建议提前在康定适应
⚠️ 过河风险：D4莫溪沟有多处涉水点，建议携带溯溪鞋
...
```

## 注意事项

- 所有安全预警必须明确、具体
- 高原路线必须强调高反风险
- 无人区路线必须强调紧急联络
- 天气恶劣时建议改期或取消
- 保险为强制推荐

## 贡献指南

欢迎提交 Issue 和 PR 来完善路线数据和装备建议。

## 许可证

MIT License

## 作者

**TimCheung-jx** - [GitHub](https://github.com/TimCheung-jx)

---

**免责声明**：本技能提供的徒步规划仅供参考，户外活动存在风险，请根据实际情况谨慎决策，确保安全。

---

## English

> **Smart Hiking Route Planner Skill** — recommends trails across China and generates day-by-day itineraries, weather forecasts, smart gear checklists, permit guides, safety warnings, local etiquette notes, and budget estimates based on hiker level, terrain preference, duration, and dates.

### Features

- **Smart route matching**: Suggests 2–3 trails matched to experience level (`Beginner` / `Novice` / `Advanced` / `Expert`), terrain, duration, and season.
- **Detailed itineraries**: Daily distance, elevation gain, route segments, and camp/lodging recommendations.
- **Smart packing & water calculators**: Auto-calculates water (`2L/day` + heat/altitude buffers), pack capacity, and sleeping-bag temperature ratings.
- **Permits, safety & budgets**: Border-pass and ticket requirements, altitude/hypothermia/wildlife warnings, LNT & local etiquette tips, and 3-tier cost estimates.
- **Community guide integration**: Search pointers for 2bulu, Fooooot, 8264, Mafengwo, and Xiaohongshu.

### Installation

```bash
# Option 1: via ClawHub
openclaw skills install hiking-planner

# Option 2: manual install
cd ~/.openclaw/workspace/skills
git clone https://github.com/TimCheung-jx/hiking-planner.git
```

### Usage

Provide your experience level, preferred terrain, trip length, dates, and target region (e.g., Western Sichuan, Yunnan, Tibet, Xinjiang) to receive a structured 11-module hiking plan.

### License & Disclaimer

MIT License · Author: **[TimCheung-jx](https://github.com/TimCheung-jx)**

**Disclaimer**: Outdoor activities carry inherent risks. Plans are for reference only — always verify current trail conditions, weather, and official notices before departing.
