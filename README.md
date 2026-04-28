# 📈 QullamaggiBot

**Automated swing-trading bot** based on Kristjan Kullamägi's momentum methodology.
Connects to Interactive Brokers (TWS / Gateway) and executes Episodic Pivots and Breakouts based on signals from a curated AI analyst.

---

## 🇮🇱 התקנה — Windows (5 דקות)

### שלב 1 — הורד את הבוט
[⬇️ QullamaggiBot-Windows.exe (Latest)](https://github.com/ronr346/qullamaggie-bot/releases/latest/download/QullamaggiBot-v3-Windows.exe)

### שלב 2 — צור תיקייה
שמור את הקובץ ב-`Desktop\QMB`

### שלב 3 — קובץ ההגדרות

[⬇️ הורד את **client_config.example.json**](https://raw.githubusercontent.com/ronr346/qullamaggie-bot/main/client_config.example.json)

1. שמור את הקובץ באותה תיקייה של ה-EXE
2. שנה את שמו ל-`client_config.json` (בלי `.example`)
3. פתח אותו ב-Notepad וערוך:
   - החלף `YOUR_API_KEY_HERE` ב-API key שקיבלת מהמנהל
4. שמור וסגור

> 💡 `ib_port: 7497` = Paper Trading | `7496` = Live (כסף אמיתי)
> 💡 ניתן להסיר את שורות `_comment_*` או להשאיר אותן — הבוט מתעלם מהן.

### שלב 4 — Interactive Brokers
1. הורד והתקן [IB TWS](https://www.interactivebrokers.com/en/trading/tws.php)
2. פתח TWS עם החשבון Paper או Live
3. **Edit → Global Configuration → API → Settings**
4. סמן ✅ Enable ActiveX and Socket Clients
5. הגדר Socket port: `7497` (paper) או `7496` (live)
6. בטל ❌ Read-Only API
7. שמור (OK)

### שלב 5 — הפעל
לחץ פעמיים על `QullamaggiBot-v3-Windows.exe`

תראה logs של חיבור, זיהוי חשבון IB, וקבלת picks.

---

## 🍎 התקנה — Mac

[⬇️ QullamaggiBot-Mac (Latest)](https://github.com/ronr346/qullamaggie-bot/releases/latest/download/QullamaggiBot-v3-Mac)

```bash
# הפוך לexecutable
chmod +x ~/Downloads/QullamaggiBot-v3-Mac

# צור תיקייה ל-config
mkdir -p ~/QMB && cd ~/QMB
mv ~/Downloads/QullamaggiBot-v3-Mac ./QullamaggiBot

# הורד את ה-config template
curl -O https://raw.githubusercontent.com/ronr346/qullamaggie-bot/main/client_config.example.json
mv client_config.example.json client_config.json

# ערוך — החלף YOUR_API_KEY_HERE ב-API key שלך
nano client_config.json

# הרץ
./QullamaggiBot
```

---

## 🆘 תמיכה

- **WhatsApp:** Omri 050-883-8123
- **שאלות על רישיון:** פנה למנהל
- **שגיאות התחברות ל-IB:** וודא ש-TWS פתוח עם API enabled

---

## ⚖️ הצהרה משפטית

הבוט הוא כלי עזר ולא יועץ השקעות מורשה. כל החלטת מסחר היא באחריות המשתמש בלבד. אין כל הבטחה לרווחים. השימוש בבוט במחשבון Live (כסף אמיתי) על אחריותך בלבד.

---

## 🔗 Links

- [Latest Release](https://github.com/ronr346/qullamaggie-bot/releases/latest)
- [All Releases](https://github.com/ronr346/qullamaggie-bot/releases)
