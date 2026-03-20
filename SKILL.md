---
name: member-manager
description: "管理組織成員（家人、同事、親戚等）的個人資料、農曆/新曆生日及紀念日，並用 OpenClaw cron 設置自動提醒。Use when: (1) 添加/編輯成員資料, (2) 設置生日或紀念日提醒, (3) 更新農曆對應的新曆日期, (4) 查看即將到來的重要日子, (5) 管理多個組織的成員。NOT for: 一般日程安排（用 calendar skill）。"
version: 1.0.0
license: MIT-0
---

# member-manager — 成員資料與生日紀念日管理

管理多個組織（家庭、同事、親戚等）中成員的個人資料、農曆/新曆生日及各類紀念日，並透過 OpenClaw cron 自動發送提醒。

## 多用戶數據隔離

此 skill 支持多用戶共享同一個 OpenClaw（例如 Telegram bot 場景）。每個用戶的數據存放在以**用戶 session key 命名的獨立目錄**，互不干擾。

### 數據路徑規則

```
~/.openclaw/workspace/users/{SESSION_KEY}/members.json
~/.openclaw/workspace/users/{SESSION_KEY}/reminders.json
```

`{SESSION_KEY}` 是 OpenClaw 的當前 session 標識符（Telegram DM 場景即為 Telegram user ID）。

**在使用任何成員數據前，必須先確定當前用戶的路徑。**

---

## 如何確定當前用戶的數據目錄

1. 從 session 上下文中獲取當前用戶的標識（Telegram user ID 或 session key）
2. 數據目錄為 `~/.openclaw/workspace/users/{user_id}/`
3. 如果目錄不存在，說明是新用戶，需要初始化（創建空的 members.json）

```python
import os, json

user_id = "<從 session context 獲取>"
base_dir = os.path.expanduser(f"~/.openclaw/workspace/users/{user_id}")
members_path = os.path.join(base_dir, "members.json")
reminders_path = os.path.join(base_dir, "reminders.json")

# 初始化新用戶
if not os.path.exists(base_dir):
    os.makedirs(base_dir, exist_ok=True)
    with open(members_path, "w") as f:
        json.dump([], f)
    with open(reminders_path, "w") as f:
        json.dump([], f)
```

---

## 數據結構

### members.json

```json
[
  {
    "id": "uuid-v4",
    "name": "張三",
    "group": "家庭",
    "relationship": "父親",
    "phone": "0912345678",
    "birthday_solar": "1955-03-15",
    "birthday_lunar": {
      "month": 2,
      "day": 13,
      "is_leap_month": false
    },
    "anniversaries": [
      {
        "label": "結婚紀念日",
        "date_solar": "1980-06-20",
        "recurring": true
      }
    ],
    "notes": "喜歡喝普洱茶",
    "created_at": "2025-01-01T00:00:00Z",
    "updated_at": "2025-01-01T00:00:00Z"
  }
]
```

### reminders.json

```json
[
  {
    "id": "uuid-v4",
    "member_id": "對應 member 的 id",
    "type": "birthday_solar | birthday_lunar | anniversary",
    "label": "張三生日",
    "advance_days": 3,
    "cron_id": "openclaw-cron-id",
    "enabled": true
  }
]
```

---

## 農曆處理

農曆轉新曆每年都會變，因此需要**每年更新**農曆生日對應的新曆日期。

```python
# 推薦使用 lunardate 庫
# pip install lunardate

from lunardate import LunarDate
from datetime import date

def lunar_to_solar(year: int, lunar_month: int, lunar_day: int, is_leap: bool = False) -> date:
    lunar = LunarDate(year, lunar_month, lunar_day, is_leap)
    return lunar.toSolarDate()

# 示例：取得今年農曆二月十三對應的新曆日期
today = date.today()
solar = lunar_to_solar(today.year, 2, 13)
print(solar)  # e.g. 2025-03-13
```

**年度更新策略：** 使用 cron 在每年 1 月 1 日自動重新計算所有農曆生日的當年新曆日期，並更新對應的提醒。

---

## 功能操作指南

### 1. 添加成員

```python
import json, os, uuid
from datetime import datetime

def add_member(base_dir, name, group, relationship="", birthday_solar=None,
               birthday_lunar=None, phone="", notes=""):
    path = os.path.join(base_dir, "members.json")
    with open(path) as f:
        members = json.load(f)

    member = {
        "id": str(uuid.uuid4()),
        "name": name,
        "group": group,
        "relationship": relationship,
        "phone": phone,
        "birthday_solar": birthday_solar,
        "birthday_lunar": birthday_lunar,
        "anniversaries": [],
        "notes": notes,
        "created_at": datetime.utcnow().isoformat() + "Z",
        "updated_at": datetime.utcnow().isoformat() + "Z"
    }
    members.append(member)

    with open(path, "w") as f:
        json.dump(members, f, ensure_ascii=False, indent=2)

    return member
```

### 2. 查看即將到來的重要日子

```python
from datetime import date, timedelta

def upcoming_events(base_dir, days_ahead=30):
    path = os.path.join(base_dir, "members.json")
    with open(path) as f:
        members = json.load(f)

    today = date.today()
    events = []

    for m in members:
        # 新曆生日
        if m.get("birthday_solar"):
            bday = date.fromisoformat(m["birthday_solar"])
            this_year = bday.replace(year=today.year)
            if today <= this_year <= today + timedelta(days=days_ahead):
                events.append({
                    "date": str(this_year),
                    "name": m["name"],
                    "type": "生日",
                    "label": f"{m['name']} 的生日"
                })
        # 紀念日
        for ann in m.get("anniversaries", []):
            if ann.get("recurring") and ann.get("date_solar"):
                aday = date.fromisoformat(ann["date_solar"])
                this_year = aday.replace(year=today.year)
                if today <= this_year <= today + timedelta(days=days_ahead):
                    events.append({
                        "date": str(this_year),
                        "name": m["name"],
                        "type": "紀念日",
                        "label": f"{m['name']} — {ann['label']}"
                    })

    return sorted(events, key=lambda e: e["date"])
```

### 3. 設置 OpenClaw Cron 提醒

```python
# 使用 OpenClaw cron action 設置提醒
# 在 SKILL.md 中，cron 提醒透過 OpenClaw 的 schedule 功能實現

def set_birthday_reminder(member, advance_days=3):
    """
    透過 OpenClaw cron 設置生日提醒。
    advance_days: 提前幾天提醒
    """
    if not member.get("birthday_solar"):
        return None

    bday = member["birthday_solar"]  # "YYYY-MM-DD"
    month, day = bday[5:7], bday[8:10]

    # OpenClaw cron 語法：每年在生日前 advance_days 天觸發
    # 注意：此處需配合 OpenClaw 的 cron.schedule action 使用
    cron_expression = f"0 9 {int(day)-advance_days} {month} *"

    return {
        "cron": cron_expression,
        "message": f"🎂 提醒：{member['name']} 的生日還有 {advance_days} 天（{month}/{day}）！"
    }
```

---

## 常用指令示例

以下是用戶可以對 AI 說的話，以及 skill 應如何回應：

| 用戶說 | AI 應執行 |
|--------|-----------|
| 幫我加一個成員：媽媽，農曆三月初五生日 | add_member + 農曆轉新曆 + 存檔 |
| 查看這個月有哪些生日 | upcoming_events(days_ahead=30) |
| 幫我提前 3 天提醒張三的生日 | set_birthday_reminder + 寫入 reminders.json |
| 更新今年所有農曆生日的新曆日期 | 遍歷 members，重新計算 lunar_to_solar |
| 顯示家庭組的所有成員 | 過濾 group == "家庭" |

---

## 注意事項

1. **農曆閏月**：`birthday_lunar.is_leap_month` 標記是否為閏月，轉換時需傳入 `is_leap=True`
2. **數據備份**：建議定期將 `~/.openclaw/workspace/users/` 整個目錄備份
3. **跨用戶隔離**：永遠不要在沒有 session key 的情況下讀寫成員數據，避免數據混用
4. **Cron 管理**：刪除成員時，同步刪除對應的 reminders.json 條目並取消 OpenClaw cron
