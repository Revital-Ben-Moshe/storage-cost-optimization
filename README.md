<p align="center"><img src="assets/banner.png" alt="Storage Cost Optimization" width="100%"></p>

<p align="center"><b>An automated daily control that catches storage-billing anomalies before the invoice is paid.</b></p>

<p align="center"><a href="mailto:revitalbm01@gmail.com?subject=%D7%AA%D7%99%D7%90%D7%95%D7%9D%20%D7%94%D7%93%D7%92%D7%9E%D7%94%3A%20%D7%91%D7%A7%D7%A8%D7%AA%20%D7%A2%D7%9C%D7%95%D7%99%D7%95%D7%AA%20%D7%90%D7%97%D7%A1%D7%95%D7%9F"><img src="https://img.shields.io/badge/%E2%9C%89%20Live%20demo-by%20appointment%20%C2%B7%20email%20me-22c5e8?style=for-the-badge" alt="Live demo by appointment: email me"></a></p>

<p align="center" dir="rtl"><b>הדגמה חיה בתיאום מראש:</b> <a href="mailto:revitalbm01@gmail.com?subject=%D7%AA%D7%99%D7%90%D7%95%D7%9D%20%D7%94%D7%93%D7%92%D7%9E%D7%94%3A%20%D7%91%D7%A7%D7%A8%D7%AA%20%D7%A2%D7%9C%D7%95%D7%99%D7%95%D7%AA%20%D7%90%D7%97%D7%A1%D7%95%D7%9F">revitalbm01@gmail.com</a></p>

<p align="center">
<img src="https://img.shields.io/badge/status-in%20daily%20use-2ea44f" alt="status: in daily use">
<img src="https://img.shields.io/badge/identified-%E2%82%AA7%2C630%20on%20one%20invoice-e8603c" alt="identified ₪7,630 on one invoice">
<img src="https://img.shields.io/badge/savings%20potential-%E2%89%88%E2%82%AA200K%20%2F%20year-e8603c" alt="savings potential about ₪200K per year">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/SheetJS-Excel-217346" alt="SheetJS">
</p>

<p align="center"><a href="#he"><b>עברית</b></a> · <a href="#english"><b>English</b></a></p>

<a id="he"></a>
<div dir="rtl">

## תוצאות

| ממצא | סכום |
|---|---|
| חשבונית אחסון וקליטה חודשית שנבדקה (נובמבר) | ₪42,817 |
| **חיובים חריגים שנמצאו בחשבונית הזו לבד** | **₪7,630 (כ-18%)** |
| ↳ 64 משטחים שחויבו יותר מפעם אחת | ₪6,820 |
| ↳ 19 פריטי מדף שחויבו כמשטחים | ₪810 |
| **חיסכון תפעולי מיידי שזוהה** | **₪2,914 בחודש (כ-₪35,000 בשנה)** |
| פוטנציאל נוסף: מלאי ותיק בלי הזמנות פתוחות | ₪3,658 בחודש |
| **סך פוטנציאל החיסכון, בחמש הדרכים** | **כ-₪200,000 בשנה (כ-40% מעלות האחסון)** |

> **חיסכון שזוהה, לא חיסכון שמומש:** הסכומים בטבלה הם ממצאים שחושבו מהחשבונית האמיתית ומדוחות המחסן. המימוש שלהם תלוי בפעולות במחסן, והחזר הסכומים שכבר חויבו תלוי בהסכם עם ספק הלוגיסטיקה.

## בקצרה

| | |
|---|---|
| **הלקוח** | חברת קמעונאות וסיטונאות שעובדת עם מחסן לוגיסטי חיצוני (השמות חסויים) |
| **התפקיד שלי** | ניתוח החשבונית, פענוח שיטת החיוב ובניית כלי הבקרה |
| **סטטוס** | בשימוש יומיומי של רכז המחסן |

## האתגר העסקי

החברה משלמת לספק לוגיסטיקה כל חודש על אחסון. היה קשה לבדוק את החשבונית, העלות המשיכה לעלות, ואף אחד לא ידע להגיד מה מניע אותה ואם החיוב נכון.

## הפתרון

**1. פענוח שיטת החיוב.** השוואה בין דוחות המחסן לחשבונית בפועל הראתה שהספק מחייב **לפי שורת קליטה ולא לפי משטח**, עם תעריף של חצי חודש ודמי קליטה. המודל אומת מול החשבונית **עד השקל**.

**2. בקרה יומית אוטומטית.** כלי בקובץ אחד שרץ בלי התקנה: רכז המחסן גורר פנימה את שני דוחות המחסן היומיים, והכלי:

- מחשב את **חיוב האחסון המצטבר מתחילת החודש** מתוך הדוחות היומיים
- **מסמן חריגות אוטומטית** לעומת היום הקודם: משטחים חדשים שיחויבו כמה פעמים, משטחים כמעט ריקים, ומלאי שעבר חצי שנה בלי הזמנות
- מדרג **חמש דרכים לחסוך**, ולכל אחת הסכום בשקלים לחודש, מה לעשות, מי עושה ועד כמה זה ודאי
- בודק את החשבונית ומייצא הכול לאקסל

## איך זה עובד

```mermaid
flowchart LR
    A[דוחות מחסן יומיים<br/>מלאי לפי מיקום · מלאי] --> B[כלי בקרה<br/>בדפדפן]
    I[חשבונית חודשית] --> V[מודל חיוב<br/>מאומת עד השקל]
    V --> B
    B --> C[חיוב מצטבר מתחילת החודש]
    B --> D[התראות חריגה יומיות]
    B --> E[פעולות חיסכון<br/>₪ · מי · ודאות]
    E --> X[דוח אקסל]
```

## הדגמה חיה

**לתיאום הדגמה חיה: [revitalbm01@gmail.com](mailto:revitalbm01@gmail.com?subject=%D7%AA%D7%99%D7%90%D7%95%D7%9D%20%D7%94%D7%93%D7%92%D7%9E%D7%94%3A%20%D7%91%D7%A7%D7%A8%D7%AA%20%D7%A2%D7%9C%D7%95%D7%99%D7%95%D7%AA%20%D7%90%D7%97%D7%A1%D7%95%D7%9F)**

בהדגמה רואים את הכלי שעובד בפועל, על **נתוני מחסן בדויים** (המוצרים, המיקומים והסכומים מומצאים): גוררים פנימה את קובצי הדוגמה, בדיוק כמו שרכז המחסן עושה כל יום.

<p align="center"><img src="screenshots/daily-control.png" alt="מסך הבקרה היומית" width="90%"></p>

## חמש הדרכים לחסוך

יחד, חמש הדרכים מגיעות לפוטנציאל חיסכון של **כ-₪200,000 בשנה, בערך 40% מעלות האחסון**.

1. **אותו משטח מחויב יותר מפעם אחת:** משטח שיש עליו כמה מוצרים מחויב פעם אחת לכל שורת קליטה
2. **משטחים כמעט ריקים:** להעביר את השארית לאזור המדפים או לאחד, ולהפסיק לשלם על המשטח
3. **מלאי ותיק בלי הזמנות:** להחליט על מבצע, החזרה לספק או חיסול לפני ה-1 בחודש
4. **איחוד משטחים חלקיים** של אותו מוצר
5. **תזמון הקליטה:** סחורה שנקלטת אחרי ה-15 בחודש מחויבת בחצי תעריף בחודש הראשון שלה

## טכנולוגיות

JavaScript · HTML · SheetJS (אקסל בדפדפן) · אחסון מקומי בדפדפן (כ-70 ימי היסטוריה) · Python (לניתוח הראשוני) · Excel

> **חיסיון:** הריפו הזה הוא סיפור לקוח (case study). הנתונים של הלקוח ושם הספק לא מתפרסמים.

</div>

---

<a id="english"></a>

## Results

| Finding | Amount |
|---|---|
| Monthly storage & intake invoice checked (November) | ₪42,817 |
| **Billing anomalies found on that one invoice** | **₪7,630 (≈18%)** |
| ↳ 64 pallets billed more than once | ₪6,820 |
| ↳ 19 shelf items billed as pallets | ₪810 |
| **Immediate operational savings identified** | **₪2,914 / month (≈₪35,000 / year)** |
| Additional potential: aged stock with no open orders | ₪3,658 / month |
| **Total savings potential, all five ways** | **≈₪200,000 / year (about 40% of the storage cost)** |

> **Identified, not yet realized:** the amounts are findings calculated from the real invoice and warehouse reports. Realizing them depends on actions in the warehouse, and recovering amounts already billed depends on the agreement with the logistics provider.

## At a glance

| | |
|---|---|
| **Client** | Retail & wholesale company using an outsourced logistics warehouse (names withheld) |
| **My role** | Invoice analysis, reverse-engineering the billing method, building the control tool |
| **Status** | In daily use by the warehouse coordinator |

## The business challenge

The company pays a logistics provider every month for storage. The invoice was hard to verify, the cost kept growing, and no one could say what drove it or whether it was billed correctly.

## The solution

**1. Reverse-engineer the billing method.** Comparing the warehouse reports with the actual invoice showed that the provider bills **per receiving line, not per pallet**, with half-month rates and an intake fee. The model was verified against the invoice **to the shekel**.

**2. Turn it into an automated daily control.** A single-file tool that runs with no installation: the coordinator drags in the two daily warehouse reports, and the tool:

- Calculates the **month-to-date storage charge** from the daily reports
- **Flags anomalies automatically** compared with the previous day: new pallets that will be billed several times, pallets that are almost empty, stock that crossed six months with no orders
- Ranks **five ways to save**, each with the ₪ amount per month, what to do, who does it, and how certain it is
- Checks the invoice and exports everything to Excel

## How it works

```mermaid
flowchart LR
    A[Daily warehouse reports<br/>stock by location · stock] --> B[Control tool<br/>in the browser]
    I[Monthly invoice] --> V[Billing model<br/>verified to the shekel]
    V --> B
    B --> C[Month-to-date charge]
    B --> D[Daily anomaly alerts]
    B --> E[Savings actions<br/>₪ · who · certainty]
    E --> X[Excel report]
```

## Live demo by appointment

**To book a live demo: [revitalbm01@gmail.com](mailto:revitalbm01@gmail.com?subject=%D7%AA%D7%99%D7%90%D7%95%D7%9D%20%D7%94%D7%93%D7%92%D7%9E%D7%94%3A%20%D7%91%D7%A7%D7%A8%D7%AA%20%D7%A2%D7%9C%D7%95%D7%99%D7%95%D7%AA%20%D7%90%D7%97%D7%A1%D7%95%D7%9F)**

The demo shows the working tool on **fictional warehouse data** (products, locations and amounts are invented): the sample files are dragged in, exactly as the coordinator does every day.

<p align="center"><img src="screenshots/daily-control.png" alt="Daily control screen" width="90%"></p>

## The five ways to save

Together, the five ways add up to a savings potential of **about ₪200,000 a year, roughly 40% of the storage cost**.

1. **Same pallet billed more than once:** a pallet holding several products is billed once per receiving line
2. **Almost-empty pallets:** move the remainder to the shelf area or consolidate, and stop paying for the pallet
3. **Aged stock without orders:** decide on a promotion, a return to the supplier or clearance before the 1st of the month
4. **Consolidating partial pallets** of the same product
5. **Timing of intake:** goods received after the 15th are billed at half rate in their first month

## Tech stack

JavaScript · HTML · SheetJS (Excel in the browser) · local browser storage (about 70 days of history) · Python (initial analysis) · Excel

---

> **Confidentiality:** this repository is a case study. The client's data and the provider's name are not published.

**Revital Ben Moshe** · AI Business Solutions · [GitHub](https://github.com/Revital-Ben-Moshe) · revitalbm01@gmail.com
