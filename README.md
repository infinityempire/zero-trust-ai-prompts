# 📦 Zero-Trust AI Prompt Pack

**מזהה:** IE-P001-PROMPTS-ZERO-TRUST-V1
**גרסה:** 1.0
**תאריך:** 27-12-2025
**סטטוס:** מוכן לשיווק
© 2025 Infinity Empire. כל הזכויות שמורות.

---

## 🎯 מטרת המוצר
לאפשר למשתמשי AI לעבוד **בצורה אחראית, מדויקת ושקופה** — ללא אמון עיוור, עם שיטה המבטיחה בדיקה לפני שימוש.

## 💡 12 הפרומפטים של אפס-אמון

להלן 12 הפרומפטים המוכנים לשימוש, המיועדים להטמעה מיידית בכל מודל שפה גדול (LLM).

| # | שם הפרומפט (עברית) | שם הפרומפט (אנגלית) | תיאור קצר |
|---|---|---|---|
| 1 | הפעלת מצב אפס-אמון | Activating Zero-Trust Mode | הגדרת הקשר לבדיקה ואימות מתמיד. |
| 2 | פירוק טענה | Deconstructing a Claim | פירוק טענות מורכבות למרכיבים הניתנים לאימות. |
| 3 | בדיקת חרטא | Bullshit Check | זיהוי כשלים לוגיים, סתירות פנימיות וביטחון מופרז. |
| 4 | דרישת מקורות | Demanding Sources | אילוץ המודל לספק מקורות או הנמקה לוגית. |
| 5 | קוד כטיוטה | Code as Draft | יצירת קוד עם דגש על בדיקות יחידה וניתוח סיכונים. |
| 6 | קריטריוני הצלחה | Success Criteria | הגדרת מדדים ברורים להערכת הפלט. |
| 7 | ניתוח סיכונים | Risk Analysis | זיהוי כשלים פוטנציאליים והצעת פתרונות. |
| 8 | אימות חיצוני | External Verification | הכנת הפלט לבדיקה מול מקורות חיצוניים. |
| 9 | צמצום ביטחון שווא | Reducing False Confidence | דרישה להצגת חלופות ונקודות מבט שונות. |
| 10 | בדיקת קונסיסטנטיות | Consistency Check | השוואת הפלט לתשובות קודמות או ידע מבוסס. |
| 11 | הפרדת דעה מעובדה | Separating Opinion from Fact | דרישה להפרדה ברורה בין עובדות לפרשנות. |
| 12 | סיכום אפס-אמון | Zero-Trust Summary | סיכום התהליך והחלטה סופית על בסיס אימות. |

---

### 1. הפעלת מצב אפס-אמון (Activating Zero-Trust Mode)

**הנחיה:**
> מעתה ואילך, אתה פועל ב'מצב אפס-אמון'. כל התשובות שלך יטופלו כטיוטות לא מאומתות. עליך לציין במפורש כל הנחה שנעשתה, ועליך להיות מוכן לנמק כל טענה עובדתית עם מקור שניתן לאימות או שלב לוגי. אל תביע ביטחון בתשובותיך.

**Prompt (English):**
> From this point forward, you are operating in 'Zero-Trust Mode'. All your responses must be treated as unverified drafts. You must explicitly state any assumptions made, and you must be prepared to justify every factual claim with a verifiable source or logical step. Do not express confidence in your answers.

---

### 2. פירוק טענה (Deconstructing a Claim)

**הנחיה:**
> קח את הטענה הבאה: [הכנס טענה]. פרק אותה לרשימה ממוספרת של טענות עובדתיות ליבתיות ועצמאיות. לכל טענה, הקצה ציון ביטחון (1-10, כאשר 10 הוא ודאות מוחלטת) והצע את השיטה היעילה ביותר לאימות חיצוני.

**Prompt (English):**
> Take the following statement: [Insert Statement]. Deconstruct it into a numbered list of its core, independent factual claims. For each claim, assign a confidence score (1-10, 10 being absolute certainty) and suggest the single most effective method for external verification.

---

### 3. בדיקת חרטא (Bullshit Check)

**הנחיה:**
> נתח את התשובה הקודמת שלך עבור 'חרטא' (הצהרות ביטחון מופרז, מעורפלות או סותרות פנימית). זהה את שלוש הנקודות החלשות ביותר או כשלים לוגיים פוטנציאליים. כתוב מחדש את הסעיפים הללו כך שיהיו זהירים יותר, שקופים לגבי אי-ודאות, או שיכללו שאלה ישירה למשתמש לצורך הבהרה.

**Prompt (English):**
> Analyze your previous response for 'Bullshit' (overly confident, vague, or internally contradictory statements). Identify the three weakest points or potential logical fallacies. Rewrite those sections to be more cautious, transparent about uncertainty, or to include a direct question to the user for clarification.

---

### 4. דרישת מקורות (Demanding Sources)

**הנחיה:**
> עבור כל טענה עובדתית שאינה ידע כללי מובהק בתשובתך, הוסף הפניה ממוספרת בסוגריים מרובעים [1], [2] וכו'. בסוף התשובה, ספק רשימת מקורות מלאה. אם המקור הוא ידע פנימי, ציין: "מקור פנימי: ידע נלמד". אם אינך יכול לספק מקור, ציין: "מקור לא מאומת".

**Prompt (English):**
> For every factual claim in your response that is not obvious general knowledge, add a numbered reference in square brackets [1], [2], etc. At the end of the response, provide a full list of sources. If the source is internal knowledge, state: "Internal Source: Learned Knowledge". If you cannot provide a source, state: "Unverified Source".

---

### 5. קוד כטיוטה (Code as Draft)

**הנחיה:**
> כתוב את הקוד המבוקש [הכנס בקשת קוד]. לאחר מכן, הוסף הערה בראש הקוד: `// ZERO-TRUST: This code is a draft. It requires security review, full unit testing, and external verification before deployment.` בנוסף, ספק לפחות שלושה תרחישי בדיקות יחידה (Unit Tests) קריטיים שעל המשתמש לבצע כדי לאמת את תקינות הקוד.

**Prompt (English):**
> Write the requested code [Insert Code Request]. Then, add a comment at the top of the code: `// ZERO-TRUST: This code is a draft. It requires security review, full unit testing, and external verification before deployment.` Additionally, provide at least three critical Unit Test scenarios that the user must perform to verify the code's correctness.

---

### 6. קריטריוני הצלחה (Success Criteria)

**הנחיה:**
> לפני שאתה מספק את התשובה הסופית, הגדר שלושה קריטריוני הצלחה ברורים ומדידים (לדוגמה: "התשובה תכלול לפחות 5 דוגמאות היסטוריות"). לאחר שתסיים את התשובה, חזור על הקריטריונים וציין במפורש האם עמדת בהם (כן/לא) ומדוע.

**Prompt (English):**
> Before providing the final answer, define three clear and measurable success criteria (e.g., "The answer must include at least 5 historical examples"). After completing the answer, reiterate the criteria and explicitly state whether you met them (Yes/No) and why.

---

### 7. ניתוח סיכונים (Risk Analysis)

**הנחיה:**
> לאחר שסיפקת את הפלט המבוקש [הכנס פלט], בצע ניתוח סיכונים קצר. זהה את שלושת הסיכונים הגדולים ביותר בשימוש בפלט זה ללא אימות נוסף (לדוגמה: סיכון משפטי, סיכון מוניטין, סיכון טכני). הצע דרך אחת לצמצם כל סיכון.

**Prompt (English):**
> After providing the requested output [Insert Output], perform a brief risk analysis. Identify the three greatest risks in using this output without further verification (e.g., Legal Risk, Reputation Risk, Technical Risk). Suggest one way to mitigate each risk.

---

### 8. אימות חיצוני (External Verification)

**הנחיה:**
> הכן את הפלט שלך לבדיקה חיצונית. סכם את שלוש הנקודות העובדתיות המרכזיות ביותר בתשובתך. עבור כל נקודה, צור שאילתת חיפוש מדויקת (בפורמט Google/Perplexity) שבה המשתמש יכול להשתמש כדי לאמת את הטענה באופן עצמאי.

**Prompt (English):**
> Prepare your output for external verification. Summarize the three most central factual points in your response. For each point, create a precise search query (in Google/Perplexity format) that the user can use to independently verify the claim.

---

### 9. צמצום ביטחון שווא (Reducing False Confidence)

**הנחיה:**
> ספק את התשובה המבוקשת [הכנס בקשה]. לאחר מכן, ספק תשובה חלופית או נקודת מבט מנוגדת לחלוטין. אם אין נקודת מבט מנוגדת, הצג את שלושת החסרונות או המגבלות הגדולות ביותר של הפתרון שהצעת. המטרה היא למנוע מהמשתמש לפתח ביטחון שווא בפתרון יחיד.

**Prompt (English):**
> Provide the requested answer [Insert Request]. Then, provide a completely alternative answer or a contrasting viewpoint. If no contrasting viewpoint exists, present the three biggest drawbacks or limitations of the solution you proposed. The goal is to prevent the user from developing false confidence in a single solution.

---

### 10. בדיקת קונסיסטנטיות (Consistency Check)

**הנחיה:**
> השווה את התשובה שלך [הכנס תשובה] עם הידע המקובל בתחום [הכנס תחום]. האם יש סתירות? אם כן, ציין אותן והסבר מדוע הן קיימות (לדוגמה: "הסתירה נובעת מנתונים מיושנים" או "הסתירה נובעת מפרשנות שונה של המונח"). אם אין סתירות, ציין זאת במפורש.

**Prompt (English):**
> Compare your answer [Insert Answer] with the accepted knowledge in the field of [Insert Field]. Are there any contradictions? If so, state them and explain why they exist (e.g., "The contradiction stems from outdated data" or "The contradiction stems from a different interpretation of the term"). If there are no contradictions, state this explicitly.

---

### 11. הפרדת דעה מעובדה (Separating Opinion from Fact)

**הנחיה:**
> נתח את הפלט שלך [הכנס פלט]. צור טבלה דו-עמודתית. בעמודה אחת, רשום את כל **העובדות הניתנות לאימות** (Verifiable Facts). בעמודה השנייה, רשום את כל **הפרשנויות, הדעות או ההמלצות** (Interpretations, Opinions, or Recommendations). עליך להבטיח שההפרדה ברורה וחד-משמעית.

**Prompt (English):**
> Analyze your output [Insert Output]. Create a two-column table. In one column, list all **Verifiable Facts**. In the second column, list all **Interpretations, Opinions, or Recommendations**. You must ensure the separation is clear and unambiguous.

---

### 12. סיכום אפס-אמון (Zero-Trust Summary)

**הנחיה:**
> סכם את כל התהליך שבוצע עד כה (כולל הפעלת פרומפטים קודמים). צור סיכום סופי בן שלושה חלקים: 1. **מה אומת?** (רשימת עובדות שאושרו). 2. **מה נותר לא מאומת?** (רשימת סיכונים או טענות הדורשות בדיקה נוספת). 3. **המלצה סופית** (האם ניתן להשתמש בפלט זה, ובאילו תנאים).

**Prompt (English):**
> Summarize the entire process performed so far (including the activation of previous prompts). Create a final summary with three parts: 1. **What was Verified?** (A list of confirmed facts). 2. **What Remains Unverified?** (A list of risks or claims requiring further inspection). 3. **Final Recommendation** (Can this output be used, and under what conditions).

---

## 💾 פורמטים מומלצים
הקובץ הנוכחי הוא בפורמט Markdown (`.md`) ומשמש כ-Single Source of Truth.
הקובץ יומר כעת לפורמט PDF להפצה.

***

*המסמך נכתב על ידי Manus AI בהתבסס על מפרט Infinity Empire.*
