# CREATE-FISCAL-YEAR-AND-QUARTERS-FUNCTION-AND-REUSE-THEM---MYSQL



This project demonstrates how to create **custom MySQL functions** to calculate **Fiscal Year** and **Fiscal Quarters** based on a given calendar date.

---

## 🚀 Why Do We Need This?

Most businesses don’t always follow the **calendar year (Jan–Dec)**. Instead, they often track performance using a **Fiscal Year** that starts and ends at different months (e.g., starting in September). Similarly, data analysis frequently requires **quarter-based reporting** (Q1, Q2, Q3, Q4).

To simplify this, we can create MySQL functions that return fiscal year and fiscal quarter directly from any date.

---

## 📌 Function 1: `FISCAL_YEAR()`
Go to functions tab and right click → create function and write this code:

### Code

```sql
CREATE FUNCTION `FISCAL_YEAR` (
CALENDAR_DATE DATE 
)
RETURNS INTEGER
DETERMINISTIC
BEGIN
	DECLARE FISCAL_YEAR INT;
    SET FISCAL_EYAR = YEAR(DATE_ADD(CALENDAR_DATE, INTERVAL 4 MONTH));
    RETURN FISCAL_YEAR;
END
```
### Result

```sql
CREATE DEFINER=`root`@`localhost` FUNCTION `FISCAL_YEAR`(
    CALENDAR_DATE DATE 
) RETURNS INT
    DETERMINISTIC
BEGIN
    DECLARE FISCAL_YEAR INT;
    SET FISCAL_YEAR = YEAR(DATE_ADD(CALENDAR_DATE, INTERVAL 4 MONTH));
    RETURN FISCAL_YEAR;
END;

```
### 🔎 Explanation

* **Input:** A calendar date.
* **Logic:** Shifts the given date **forward by 4 months**.

  * Example: `2020-10-01` (Oct 1, 2020) → shifted to `2021-02-01`.
* **Output:** Returns the **year** of the shifted date, which represents the **Fiscal Year**.

  * If fiscal year starts in **September**, then:

    * Sept 2020 → Fiscal Year 2021
    * March 2021 → Fiscal Year 2021

---

## 📌 Function 2: `QUARTERS()`

### Code

```sql
CREATE FUNCTION `QUARTERS` (
CALENDAR_DATE DATE 
)
RETURNS CHAR(2)
DETERMINISTIC
BEGIN
	DECLARE M TINYINT;
    DECLARE QTR CHAR(2);
    SET M = MONTH(CALENDAR_DATE);
    CASE
		WHEN M IN (9,10,11) THEN
        SET QTR = "Q1";
        WHEN M IN (12,1,2) THEN
        SET QTR = "Q2";
        WHEN M IN (3,4,5) THEN
        SET QTR = "Q3";
        WHEN M IN (6,7,8) THEN
        SET QTR = "Q4";
	END CASE;
END
```
### Result

```sql
CREATE DEFINER=`root`@`localhost` FUNCTION `QUARTERS`(
    CALENDAR_DATE DATE
) RETURNS CHAR(2) CHARSET utf8mb4
    DETERMINISTIC
BEGIN
    DECLARE M TINYINT;
    DECLARE QTR CHAR(2);
    SET M = MONTH(CALENDAR_DATE);

    CASE
        WHEN M IN (9,10,11) THEN SET QTR = 'Q1';
        WHEN M IN (12,1,2)  THEN SET QTR = 'Q2';
        WHEN M IN (3,4,5)   THEN SET QTR = 'Q3';
        WHEN M IN (6,7,8)   THEN SET QTR = 'Q4';
    END CASE;

    RETURN QTR;
END;

```
### 🔎 Explanation

* **Input:** A calendar date.
* **Logic:** Extracts the month number (`M`) and assigns it to the correct **Fiscal Quarter**.

  * Sept–Nov → **Q1**
  * Dec–Feb → **Q2**
  * Mar–May → **Q3**
  * Jun–Aug → **Q4**
* **Output:** Returns `Q1`, `Q2`, `Q3`, or `Q4`.

---

## 🛠️ Example Usage

```sql
SELECT 
    '2020-10-15' AS Date,
    FISCAL_YEAR('2020-10-15') AS Fiscal_Year,
    QUARTERS('2020-10-15') AS Fiscal_Quarter;

-- Output:
-- Date        | Fiscal_Year | Fiscal_Quarter
-- 2020-10-15  | 2021        | Q1
```

```sql
SELECT * 
FROM FACT_SALES_MONTHLY
	WHERE CUSTOMER_CODE = 90002002
    AND FISCAL_YEAR(DATE)=2021 
    AND QUARTERS(DATE) ="Q4"
ORDER BY `DATE` ASC;
```

---

## ✅ Benefits

* No need to calculate fiscal year/quarter manually in every query.
* Functions are **reusable** across multiple datasets.
* Keeps **business reporting logic consistent** in SQL.

---
