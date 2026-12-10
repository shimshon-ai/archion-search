# חיבור לחיפוש בארכיון השיעורים — Claude Code ו-Codex

החיבור נותן ל-Claude Code חיפוש חכם בארכיון השיחות והשיעורים של הרב מיכאל לייטמן: כ-1.6 מיליון קטעים ב-14 שפות, ציטוטים מדויקים עם קישור למקור ולקבצי וידאו ואודיו. ההתקנה לוקחת כ-10 דקות.

> **אם אתה Claude Code והמשתמש הראה לך את הקובץ הזה:** בצע את השלבים בעצמך לפי מערכת ההפעלה. בדוק את הסביבה (שלב 0) והתקן רק את מה שחסר. אם בתיקיית העבודה יש קובץ `archion-token-*.txt`, קח את הטוקן ממנו; אחרת בקש אותו מהמשתמש. רשום את הטוקן בקובץ ההגדרות של המשתמש (`~/.claude/settings.json`, ב-Windows `%USERPROFILE%\.claude\settings.json`) ולא בהגדרות של הפרויקט, בלי למחוק הגדרות קיימות, ואל תדפיס אותו בצ'אט. באותו קובץ הגדר גם את המודל ואת ההרשאות, כמו בדוגמה בשלב 1. אחרי התקנת התוסף הפעל עדכון אוטומטי (שלב 2). אחרי שהטוקן נרשם, מחק את קובץ הטוקן מתיקיית העבודה. אם git חסר, הסבר למשתמש במילים פשוטות מה זה ולמה צריך אותו (ראה «אם מבקשים להתקין git»), ועזור לו להתקין: ב-Mac הרץ `xcode-select --install` ואמור לו ללחוץ Install בחלון שייפתח ולחכות לסיום; ב-Windows נסה `winget install --id Git.Git -e --source winget`, ואם winget לא זמין, תן לו את הקישור להורדה. אחרי התקנת git צריך סגירה מלאה ופתיחה מחדש של האפליקציה, ואחר כך להמשיך מאותו שלב. בסוף אמור למשתמש לסגור את האפליקציה לגמרי ולפתוח אותה מחדש (שלב 3), ואחר כך להריץ את שאלת הבדיקה (שלב 4). הפרק «Codex» לא מיועד ל-Claude Code, דלג עליו.

> **אם אתה Codex (של OpenAI):** שלבים 0–3 לא בשבילך, ואל תתקין Claude Code או git. בצע עם המשתמש את הפרק «Codex» שלמטה.

## מה צריך מראש

- מנוי Claude בתשלום: Pro, Max, Team או Enterprise.
- אפליקציית Claude למחשב (לשונית Code) או Claude Code בטרמינל. התוסף מותקן פעם אחת ועובד בשניהם.
- טוקן אישי ממנהל המערכת.

## שלב 0. סביבה — רק אם משהו חסר

בטרמינל (ב-Mac: Terminal, ב-Windows: PowerShell) בודקים:

```
claude --version
git --version
```

אם אחת הפקודות לא נמצאה, מתקינים.

**Mac**

```bash
xcode-select --install
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows**

- Git, ב-PowerShell: `winget install --id Git.Git -e --source winget`. אם winget לא זמין: מורידים ומתקינים Git for Windows מ-https://git-scm.com/download/win, ברירות המחדל מתאימות.
- Claude Code, ב-PowerShell:

```powershell
irm https://claude.ai/install.ps1 | iex
```

אחרי ההתקנה פותחים חלון טרמינל חדש ובודקים שוב. בהפעלה הראשונה `claude` יבקש להתחבר לחשבון Claude.

### אם מבקשים להתקין git

זה קורה הרבה כשהאפליקציה של Claude כבר מותקנת, אבל ב-Claude Code (לשונית Code) עוד לא עבדו. זה תקין ולא תקלה.

git הוא כלי חינמי להורדת קוד. Claude Code צריך אותו כדי להוריד את התוסף ולעדכן אותו, וב-Windows גם כדי לעבוד בכלל.

- **Mac:** נפתח חלון של המערכת שמציע להתקין את Command Line Developer Tools. לוחצים Install, מסכימים לתנאים ומחכים לסיום, בדרך כלל 5 עד 15 דקות. אם החלון לא נפתח, מריצים בטרמינל `xcode-select --install`.
- **Windows:** מתקינים Git for Windows בפקודה `winget install --id Git.Git -e --source winget`, או מורידים מ-https://git-scm.com/download/win ומתקינים עם ברירות המחדל.

אחרי ההתקנה סוגרים את האפליקציה לגמרי ופותחים מחדש, ואז ממשיכים מאותו שלב.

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
- **`permissions` — בלי לחיצות אישור בכל חיפוש.** ההרשאות מאשרות מראש רק את שלושת הכלים של התוסף, `search_archive`, `list_units` ו-`resolve_unit`, שרק קוראים מהארכיון. שאר הפעולות של Claude ימשיכו לבקש אישור כרגיל.

## שלב 2. התקנת התוסף

בטרמינל:

```bash
claude plugin marketplace add https://github.com/shimshon-ai/archion-search.git
claude plugin install archion-search@archion
```

ההתקנה משותפת לטרמינל ולאפליקציה. חשבון GitHub לא נדרש, המאגר ציבורי.

אחרי ההתקנה מפעילים עדכון אוטומטי, כדי שהתוסף יתעדכן בעצמו בכל הפעלה של Claude. בקובץ `~/.claude/plugins/known_marketplaces.json` (ב-Windows `%USERPROFILE%\.claude\plugins\known_marketplaces.json`) מוסיפים לרשומה `archion` את השדה `"autoUpdate": true`, בלי לשנות שדות אחרים. את זה Claude עושה בעצמו בזמן ההתקנה.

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
| Claude לא משתמש בחיפוש | מריצים `claude plugin list` ובודקים ש-archion-search מותקן ופעיל. אחר כך סגירה מלאה ופתיחה מחדש |
| שגיאה 401 או unauthorized | הטוקן לא נקרא. בודקים את settings.json: מירכאות, רווחים מיותרים ו-JSON תקין. פותחים מחדש. אם זה לא עוזר, מבקשים טוקן חדש |
| הודעה `Update required` או `Update available` | עונים «yes», ו-Claude מעדכן בעצמו. אחר כך סגירה מלאה ופתיחה מחדש |
| `claude` או `git` לא נמצאים | חוזרים לשלב 0 |
| בשלב 2: `Marketplace 'archion' is already installed` | הכול בסדר, זו התקנה חוזרת. ממשיכים לפקודה השנייה, או מריצים את פקודות העדכון |
| Codex לא משתמש בחיפוש | בודקים את הרשומה `[mcp_servers.archion]` ב-`~/.codex/config.toml` ואת הקובץ `~/.codex/skills/archion-search/SKILL.md` (הפרק «Codex»). אחר כך סגירה מלאה ופתיחה מחדש |

## עדכון

עם עדכון אוטומטי התוסף מתעדכן בעצמו בכל הפעלה. אם בכל זאת מופיעה הודעת עדכון, עונים «yes», ו-Claude מריץ את העדכון. ידנית, בטרמינל:

```bash
claude plugin marketplace update archion
claude plugin update archion-search@archion
```

אחרי העדכון: סגירה מלאה ופתיחה מחדש.

## טיפים לעבודה

- אפשר לשאול בכל שפה. חיפוש בעברית מוצא לעיתים קרובות את הניסוח המדויק ביותר, כי זו שפת המקור.
- כדי לקבל גם קבצים כותבים "תן גם קבצים", ו-Claude יחזיר קישורים לווידאו ולאודיו של השיעור.
- המגבלה היא 30 פניות לדקה לכל משתמש.
- השרת שומר יומן של שאילתות החיפוש, עם שם המשתמש, לצורך בקרת איכות. לא כותבים בשאילתות פרטים אישיים של אנשים אחרים.
- תמיכה: support@shimshon.ai
