# חיבור לחיפוש בארכיון השיעורים — Claude Code ו-Codex

החיבור נותן ל-Claude Code חיפוש חכם בארכיון השיחות והשיעורים של הרב מיכאל לייטמן: כ-1.6 מיליון קטעים ב-14 שפות, ציטוטים מדויקים עם קישור למקור ולקבצי וידאו ואודיו. ההתקנה לוקחת כמה דקות ולא צריך בשבילה git.

> **אם אתה Claude Code והמשתמש הראה לך את הקובץ הזה:** בצע את השלבים בעצמך לפי מערכת ההפעלה. אל תתקין שום דבר במערכת: לא git ולא Claude Code לטרמינל, אין בהם צורך. את פקודות התוסף הרץ באמצעות אותה תוכנת Claude Code שבה אתה פועל עכשיו: הנתיב שלה נמצא במשתנה הסביבה `CLAUDE_CODE_EXECPATH` (ב-bash וב-zsh זה `"$CLAUDE_CODE_EXECPATH"`, ב-PowerShell `& $env:CLAUDE_CODE_EXECPATH`). אם המשתנה מוגדר, אל תשתמש בפקודה `claude` מה-PATH: ייתכן שבמחשב מותקנת גרסה ישנה. בדוק את הגרסה (שלב 0). אם בתיקיית העבודה יש קובץ `archion-token-*.txt`, קח את הטוקן ממנו; אחרת בקש אותו מהמשתמש. רשום את הטוקן בקובץ ההגדרות של המשתמש (`~/.claude/settings.json`, ב-Windows `%USERPROFILE%\.claude\settings.json`) ולא בהגדרות של הפרויקט, בלי למחוק הגדרות קיימות, ואל תדפיס אותו בצ'אט. באותו קובץ הגדר גם את המודל ואת ההרשאה, כמו בדוגמה בשלב 1. התקן את התוסף בשתי הפקודות (שלב 2) וודא לפי התשובה שלהן ששתיהן הצליחו. אחרי שהטוקן נרשם, מחק את קובץ הטוקן מתיקיית העבודה. אם התוסף `archion-search` כבר מותקן והחיפוש עובד, אל תתקין שום דבר מחדש. בסוף אמור למשתמש לסגור את האפליקציה לגמרי ולפתוח אותה מחדש (שלב 3), ואחר כך להריץ את שאלת הבדיקה (שלב 4). הפרק «Codex» לא מיועד ל-Claude Code, דלג עליו.

> **אם אתה Codex (של OpenAI):** שלבים 0–3 לא בשבילך, ואל תתקין Claude Code או git. בצע עם המשתמש את הפרק «Codex» שלמטה.

## מה צריך מראש

- מנוי Claude בתשלום: Pro, Max, Team או Enterprise.
- אפליקציית Claude למחשב (לשונית Code) או Claude Code בטרמינל, בגרסת Claude Code 2.1.224 ומעלה. התוסף מותקן פעם אחת ועובד בשניהם.
- טוקן אישי ממנהל המערכת.

## שלב 0. גרסה

התקנה בלי git עובדת ב-Claude Code החל מגרסה 2.1.224. בודקים:

```bash
"$CLAUDE_CODE_EXECPATH" --version
```

ב-PowerShell: `& $env:CLAUDE_CODE_EXECPATH --version`. בטרמינל רגיל, מחוץ ל-Claude Code: `claude --version`.

אם הגרסה ישנה יותר, מעדכנים את אפליקציית Claude (היא מתעדכנת בעצמה, מספיק לסגור אותה ולפתוח מחדש) או מריצים בטרמינל `claude update`, ומתחילים מההתחלה.

לא צריך git, לא ב-Mac ולא ב-Windows. אם בעבר Claude ביקש להתקין אותו, לחיבור הזה כבר אין בו צורך.

## שלב 1. הטוקן

הטוקן נרשם בקובץ ההגדרות של Claude Code ולא כמשתנה סביבה בטרמינל. אפליקציה שנפתחת מה-Dock או מתפריט התחל לא רואה משתנים שהוגדרו ב-`.zshrc` או בטרמינל.

מיקום הקובץ:

- Mac: `~/.claude/settings.json`
- Windows: `%USERPROFILE%\.claude\settings.json`

מוסיפים בקובץ את המפתח `env`. אם הקובץ כבר קיים, מוסיפים את המפתח ולא מוחקים את מה שכבר כתוב בו.

```json
{
  "env": {
    "ARCHION_MCP_TOKEN": "הטוקן-שלך"
  },
  "model": "claude-opus-5-5",
  "permissions": {
    "allow": [
      "mcp__plugin_archion-search_archion"
    ]
  }
}
```

הטוקן אישי: לא שולחים אותו לאחרים, לא שומרים במסמכים משותפים ולא מעלים ל-git.

שתי השורות הנוספות בדוגמה משפרות את העבודה:

- **`model` — מודל Opus 5.5.** החיפוש בארכיון הוא עבודה של כמה סבבים: לנסח, לבדוק, לנסח מחדש ולבחור. מודל חזק עושה אותה טוב יותר באופן מורגש. ההגדרה הופכת את Opus 5.5 לברירת המחדל בכל השיחות. Opus מנצל את מכסת המנוי מהר יותר; אפשר גם להשאיר את ברירת המחדל ולבחור Opus 5.5 בבורר המודלים רק לחיפוש.
- **`permissions` — בלי לחיצות אישור בכל חיפוש.** ההרשאה מאשרת מראש רק את שלושת הכלים של התוסף, `search_archive`, `list_units` ו-`resolve_unit`, שרק קוראים מהארכיון. שאר הפעולות של Claude ימשיכו לבקש אישור כרגיל.

## שלב 2. התקנת התוסף

שתי פקודות. הראשונה מחברת את המקור לפי הכתובת שלו, השנייה מורידה ממנו את התוסף.

ב-Mac וב-Linux:

```bash
"$CLAUDE_CODE_EXECPATH" plugin marketplace add https://raw.githubusercontent.com/shimshon-ai/archion-search/main/nogit/marketplace.json
"$CLAUDE_CODE_EXECPATH" plugin install archion-search@archion
```

ב-Windows, ב-PowerShell:

```powershell
& $env:CLAUDE_CODE_EXECPATH plugin marketplace add https://raw.githubusercontent.com/shimshon-ai/archion-search/main/nogit/marketplace.json
& $env:CLAUDE_CODE_EXECPATH plugin install archion-search@archion
```

מי שמתקין בעצמו בטרמינל רגיל, מחוץ ל-Claude Code, כותב `claude` במקום המשתנה.

כל פקודה עונה בשורה עם ✔: בהתקנה ראשונה `Successfully`, בהתקנה חוזרת `already`. שורה עם ✘ פירושה שגיאה, ראו «תקלות». ההתקנה משותפת לטרמינל ולאפליקציה. חשבון GitHub לא נדרש, המקור ציבורי.

## שלב 3. סגירה מלאה ופתיחה מחדש

התוסף והטוקן נטענים רק בהפעלה חדשה. סגירת החלון לא מספיקה.

- **Mac:** בתפריט Claude בוחרים Quit Claude, או Cmd+Q. אחר כך פותחים מחדש.
- **Windows:** לוחצים לחיצה ימנית על אייקון Claude במגש המערכת ובוחרים Quit. אם האייקון לא מופיע, מסיימים את התהליך Claude במנהל המשימות. אחר כך פותחים מחדש.
- **טרמינל:** יוצאים מ-Claude Code בפקודה `/exit` ומפעילים `claude` מחדש.

## שלב 4. בדיקה

בשיחה חדשה כותבים:

> מצא בארכיון קטעים על כך שהצלחה לא מביאה מילוי

כך נראית הצלחה: Claude פונה לכלי `search_archive` שתיים עד ארבע פעמים ומנסח מחדש בין הפניות. בסוף הוא מחזיר כמה קטעים. לכל קטע יש ציטוט מדויק, שם ותאריך השיעור, קישור ל-kabbalahmedia.info ושורה שמסבירה למה הוא נבחר. בסוף מופיע מה נפסל.

אם ההרשאה משלב 1 רשומה, Claude לא יבקש אישור לחיפוש. אם בכל זאת מופיעה בקשת אישור, בודקים את השורה `permissions` ב-settings.json.

## Codex

*הפרק הזה מיועד רק ל-Codex. אם אתה Claude Code, דלג עליו: השלבים שלך הם 0–4 שלמעלה.*

ב-Codex (באפליקציה, בטרמינל או בעורך) מתקינים שני דברים: חיבור לשרת החיפוש ואת שיטת החיפוש. לא צריך Claude Code ולא צריך git. צריך Codex וטוקן אישי.

תיקיית ההגדרות של Codex היא `~/.codex`, ב-Windows `%USERPROFILE%\.codex`; אם מוגדר המשתנה `CODEX_HOME`, אז התיקייה שבו. אם כדי לכתוב בתיקייה הזו או להוריד קובץ צריך הרשאה, הסבר למשתמש למה ובקש ממנו לאשר.

**1. הטוקן.** קח אותו מהקובץ `archion-token-*.txt` בתיקיית העבודה; אחרת בקש אותו מהמשתמש. אל תדפיס אותו בצ'אט. אם אין קובץ וב-`config.toml` כבר יש רשומה של השרת שלנו עם טוקן, השאר את הטוקן הזה.

**2. חיבור לשרת.** הוסף את הרשומה ל-`config.toml` שבתיקיית ההגדרות, בלי למחוק את מה שכבר כתוב שם. אם כבר יש רשומה `[mcp_servers.archion]`, החלף אותה. אם השרת שלנו (`ai.kabacademy.com/archion-mcp`) רשום בשם אחר, אל תוסיף רשומה שנייה, אלא תקן את הקיימת.

```toml
[mcp_servers.archion]
url = "https://ai.kabacademy.com/archion-mcp/mcp"
http_headers = { "Authorization" = "Bearer הטוקן-שלך" }
```

הטוקן נכתב ישירות בקובץ: אפליקציה שנפתחת מה-Dock או מתפריט התחל לא רואה משתנים מהטרמינל. את התוסף משלב 2 לא מתקינים ב-Codex: כתובת השרת בו כתובה באמצעות משתנים, ו-Codex לא מפענח אותם.

**3. שיטת החיפוש.** הורד את הקובץ שלה לתיקיית הכישורים (skills) של Codex. ב-Mac וב-Linux:

```bash
mkdir -p ~/.codex/skills/archion-search
curl -fsSL https://raw.githubusercontent.com/shimshon-ai/archion-search/main/plugin/skills/archion-search/SKILL.md -o ~/.codex/skills/archion-search/SKILL.md
```

ב-Windows, ב-PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills\archion-search" | Out-Null
Invoke-WebRequest https://raw.githubusercontent.com/shimshon-ai/archion-search/main/plugin/skills/archion-search/SKILL.md -OutFile "$env:USERPROFILE\.codex\skills\archion-search\SKILL.md" -UseBasicParsing
```

בדוק שבקובץ שהורד יש שורה `skill_version:`. אם archion-search כבר מופיע ברשימת הכישורים שלך בתיקייה אחרת (בתיקיית פרויקט, מתוך תוסף), אל תיצור עותק שני: הורד את הקובץ מעל כל עותק קיים. אחרת Codex יראה שתי שיטות חיפוש בגרסאות שונות.

**4. סיום.** מחק את קובץ הטוקן מתיקיית העבודה. אמור למשתמש לסגור את האפליקציה לגמרי, לא רק את החלון (בטרמינל — לצאת מ-Codex), לפתוח אותה מחדש ולכתוב בשיחה חדשה את שאלת הבדיקה משלב 4. הצלחה נראית אותו דבר: שתיים עד ארבע פניות ל-`search_archive` עם ניסוחים חדשים, וקטעים עם ציטוטים וקישורים.

את שיטת החיפוש ב-Codex מעדכנים באותה הורדה (סעיף 3). כשתצא גרסה חדשה, השרת עצמו ישלח הודעה עם השלבים ל-Codex.

## תקלות

| מה רואים | מה עושים |
|---|---|
| Claude לא משתמש בחיפוש | מבקשים מ-Claude להריץ `"$CLAUDE_CODE_EXECPATH" plugin list` ובודקים ש-archion-search מותקן ופעיל. אחר כך סגירה מלאה ופתיחה מחדש |
| שגיאה 401 או unauthorized | הטוקן לא נקרא. בודקים את settings.json: מירכאות, רווחים מיותרים ו-JSON תקין. פותחים מחדש. אם זה לא עוזר, מבקשים טוקן חדש |
| הודעה `Update required` או `Update available` | עונים «yes», ו-Claude מעדכן בעצמו. אחר כך סגירה מלאה ופתיחה מחדש |
| בשלב 2: `Invalid marketplace schema from URL: plugins.0.source: Invalid input` | את הפקודה הריצה גרסה ישנה של Claude Code, שלא יודעת להתקין תוסף מקובץ zip. חוזרים לשלב 0 ומריצים את הפקודות דרך `CLAUDE_CODE_EXECPATH` ולא דרך `claude` |
| בשלב 2: `Cannot add marketplace "archion": its source doesn't match…` | כבר מחובר אצלך המקור הקודם, דרך git, והתוסף מותקן. לא צריך לשנות כלום: עוברים לשלב 4 |
| בשלב 2: `already on disk` או `already installed` | זו התקנה חוזרת, הכול בסדר |
| Codex לא משתמש בחיפוש | בודקים את הרשומה `[mcp_servers.archion]` ב-`~/.codex/config.toml` ואת הקובץ `~/.codex/skills/archion-search/SKILL.md` (הפרק «Codex»). אחר כך סגירה מלאה ופתיחה מחדש |

## עדכון

כשיוצאת גרסה חדשה, שרת החיפוש מודיע על כך בתשובה שלו, ו-Claude מציע לעדכן. עונים «yes». ידנית:

```bash
"$CLAUDE_CODE_EXECPATH" plugin marketplace update archion
"$CLAUDE_CODE_EXECPATH" plugin update archion-search@archion
```

ב-PowerShell כותבים `& $env:CLAUDE_CODE_EXECPATH` במקום `"$CLAUDE_CODE_EXECPATH"`.

אחרי העדכון: סגירה מלאה ופתיחה מחדש.

## טיפים לעבודה

- אפשר לשאול בכל שפה. חיפוש בעברית מוצא לעיתים קרובות את הניסוח המדויק ביותר, כי זו שפת המקור.
- כדי לקבל גם קבצים כותבים "תן גם קבצים", ו-Claude יחזיר קישורים לווידאו ולאודיו של השיעור.
- המגבלה היא 30 פניות לדקה לכל משתמש.
- השרת שומר יומן של שאילתות החיפוש, עם שם המשתמש, לצורך בקרת איכות. לא כותבים בשאילתות פרטים אישיים של אנשים אחרים.
- תמיכה: support@shimshon.ai
