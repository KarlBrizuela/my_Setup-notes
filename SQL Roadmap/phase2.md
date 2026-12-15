# SQL Learning Notes

# Phase 2 – SQL Filtering and Operators



## Table of Contents

| Lesson | Topic |
|---|---|
| 01 | [Comparison Operators](#01-comparison-operators) |
| 02 | [AND, OR, NOT](#02-and-or-not) |
| 03 | [BETWEEN](#03-between) |
| 04 | [IN and NOT IN](#04-in-and-not-in) |
| 05 | [LIKE and Wildcards](#05-like-and-wildcards) |
| 06 | [IS NULL and IS NOT NULL](#06-is-null-and-is-not-null) |
| 07 | [Combining Multiple Conditions](#07-combining-multiple-conditions) |
| 08 | [CASE WHEN](#08-case-when) |

---

## Sample Database for Phase 2

Gagamitin natin ang `students` table para sa mga examples.

### Students Table

| student_id | full_name | age | course | grade | city |
|---|---|---:|---|---:|---|
| 1 | Ana Cruz | 20 | BSCS | 95 | Manila |
| 2 | Mark Reyes | 21 | BSIT | 85 | Quezon City |
| 3 | Lea Santos | 19 | BSCS | 92 | Manila |
| 4 | John Dela Cruz | 22 | BSIT | 75 | Makati |
| 5 | Peter Garcia | 18 | BSBA | 88 | NULL |
| 6 | Maria Lopez | 20 | BSCS | 65 | Pasig |

---

## 01. Comparison Operators

Ang **Comparison Operators** ay ginagamit para ikumpara ang dalawang values.

Usually ginagamit ito kasama ng `WHERE` para mag-filter ng records.

### Common Comparison Operators

| Operator | Meaning | Example |
|---|---|---|
| = | Equal to | age = 20 |
| <> | Not equal to | age <> 20 |
| != | Not equal to | age != 20 |
| > | Greater than | age > 20 |
| < | Less than | age < 20 |
| >= | Greater than or equal | age >= 20 |
| <= | Less than or equal | age <= 20 |

### Equal To (=)

```sql
SELECT *
FROM students
WHERE course = 'BSCS';
```

Meaning: Kunin lahat ng students na BSCS ang course.

### Not Equal To (<>)

```sql
SELECT *
FROM students
WHERE course <> 'BSCS';
```

Meaning: Kunin ang students na hindi BSCS ang course.

### Greater Than (>)

```sql
SELECT *
FROM students
WHERE age > 20;
```

Meaning: Kunin ang students na mas matanda sa 20.

### Less Than (<)

```sql
SELECT *
FROM students
WHERE age < 20;
```

Meaning: Kunin ang students na mas bata sa 20.

### Greater Than or Equal (>=)

```sql
SELECT *
FROM students
WHERE grade >= 90;
```

Meaning: Kunin ang students na may grade na 90 pataas.

### Less Than or Equal (<=)

```sql
SELECT *
FROM students
WHERE grade <= 75;
```

Meaning: Kunin ang students na may grade na 75 pababa.

**Remember:**

- `=` means equal.
- `<>` means not equal.
- `>` means greater than.
- `<` means less than.
- `>=` means greater than or equal.
- `<=` means less than or equal.

---

## 02. AND, OR, NOT

Ang `AND`, `OR`, at `NOT` ay logical operators na ginagamit para kontrolin ang conditions sa SQL.

### AND

Ginagamit ang `AND` kapag kailangan na parehong TRUE ang lahat ng conditions.

```sql
SELECT *
FROM students
WHERE course = 'BSCS'
AND age >= 20;
```

Meaning:

Kunin lang ang students na:
- BSCS ang course.
- At age 20 pataas.

**Important:** Parehong condition dapat true.

### OR

Ginagamit ang `OR` kapag kahit isa sa mga conditions ay TRUE.

```sql
SELECT *
FROM students
WHERE course = 'BSCS'
OR course = 'BSIT';
```

Meaning:

Kunin ang students na:
- BSCS ang course.
- O kaya BSIT ang course.

**Important:** Kahit isang condition lang ang true, puwedeng maisama ang record.

### NOT

Ginagamit ang `NOT` para baliktarin ang result ng condition.

```sql
SELECT *
FROM students
WHERE NOT course = 'BSCS';
```

Meaning: Kunin ang students na hindi BSCS ang course.

### Comparison of AND, OR, and NOT

| Operator | Requirement |
|---|---|
| AND | Lahat ng conditions ay TRUE |
| OR | At least one condition is TRUE |
| NOT | Baliktarin ang condition |

**Analogy:**

- AND = Kailangan mong pumasa sa Math AND English.
- OR = Puwedeng pumasa sa Math OR English.
- NOT = Hindi kabilang sa selected condition.

---

## 03. BETWEEN

Ang `BETWEEN` ay ginagamit para mag-filter ng values na nasa loob ng isang range.

Kasama sa `BETWEEN` ang starting at ending values.

### Example

```sql
SELECT *
FROM students
WHERE age BETWEEN 18 AND 20;
```

Meaning: Kunin ang students na ang age ay mula 18 hanggang 20, kasama ang 18 at 20.

### BETWEEN with Grades

```sql
SELECT *
FROM students
WHERE grade BETWEEN 80 AND 90;
```

Meaning: Kunin ang students na may grade na 80 hanggang 90.

### BETWEEN with NOT

```sql
SELECT *
FROM students
WHERE age NOT BETWEEN 18 AND 20;
```

Meaning: Kunin ang students na hindi kabilang sa age range na 18 hanggang 20.

### BETWEEN with Dates

```sql
SELECT *
FROM orders
WHERE order_date BETWEEN '2026-01-01' AND '2026-12-31';
```

Meaning: Kunin ang orders na nasa date range na iyon.

**Remember:**

```sql
BETWEEN minimum_value AND maximum_value
```

Inclusive ang `BETWEEN`, ibig sabihin kasama ang minimum at maximum values.

---

## 04. IN and NOT IN

Ang `IN` ay ginagamit para mag-check kung ang isang value ay kabilang sa listahan ng selected values.

Ang `NOT IN` naman ay ginagamit para kunin ang values na hindi kabilang sa listahan.

### IN

```sql
SELECT *
FROM students
WHERE course IN ('BSCS', 'BSIT');
```

Meaning: Kunin ang students na BSCS o BSIT ang course.

Equivalent ito sa:

```sql
SELECT *
FROM students
WHERE course = 'BSCS'
OR course = 'BSIT';
```

### NOT IN

```sql
SELECT *
FROM students
WHERE course NOT IN ('BSCS', 'BSIT');
```

Meaning: Kunin ang students na hindi BSCS at hindi BSIT ang course.

### IN with Multiple Values

```sql
SELECT *
FROM students
WHERE city IN ('Manila', 'Makati', 'Pasig');
```

Meaning: Kunin ang students na nakatira sa Manila, Makati, o Pasig.

**Remember:**

| Operator | Meaning |
|---|---|
| IN | Kasama sa listahan |
| NOT IN | Hindi kasama sa listahan |

**Important:** Mag-ingat kapag gumagamit ng `NOT IN` kung may `NULL` sa listahan ng values. Sa SQL, ang `NULL` ay may special behavior at maaaring magresulta sa unexpected filtering. Kung kailangan, gumamit ng `NOT EXISTS`.

---

## 05. LIKE and Wildcards

Ang `LIKE` ay ginagamit para maghanap ng text na tumutugma sa isang pattern.

Useful ito kapag hindi mo alam ang buong pangalan o text na hinahanap mo.

### Wildcards

May dalawang commonly used wildcards:

| Wildcard | Meaning |
|---|---|
| % | Zero or more characters |
| _ | Exactly one character |

### Percentage (%) Wildcard

Ang `%` ay puwedeng kumatawan sa zero, one, o maraming characters.

#### Starts With

```sql
SELECT *
FROM students
WHERE full_name LIKE 'A%';
```

Meaning: Hanapin ang names na nagsisimula sa letter A.

Example:
- Ana Cruz
- Andrew Santos

#### Ends With

```sql
SELECT *
FROM students
WHERE full_name LIKE '%a';
```

Meaning: Hanapin ang names na nagtatapos sa letter a.

Example:
- Ana
- Maria

#### Contains

```sql
SELECT *
FROM students
WHERE full_name LIKE '%an%';
```

Meaning: Hanapin ang names na mayroong `an` sa kahit anong position.

Example:
- Ana Cruz
- Mark Reyes

### Underscore (_) Wildcard

Ang `_` ay kumakatawan sa eksaktong isang character.

```sql
SELECT *
FROM students
WHERE full_name LIKE '_na%';
```

Meaning: Hanapin ang names na ang second at third characters ay `na`.

Example:
- Ana Cruz

### More LIKE Examples

```sql
-- Starts with M
WHERE full_name LIKE 'M%';

-- Ends with s
WHERE full_name LIKE '%s';

-- Contains ar
WHERE full_name LIKE '%ar%';

-- Exactly three characters before the remaining text
WHERE full_name LIKE '___%';
```

**Remember:**

- `'A%'` = Starts with A.
- `'%A'` = Ends with A.
- `'%A%'` = Contains A.
- `'_A%'` = Second character is A.

Note: Case sensitivity ng `LIKE` ay depende sa database at collation settings.

---

## 06. IS NULL and IS NOT NULL

Sa SQL, ang `NULL` ay nangangahulugang walang value o unknown value.

Hindi ito katulad ng:
- Zero (`0`)
- Empty string (`''`)
- Space (`' '`)

### IS NULL

Ginagamit ang `IS NULL` para maghanap ng records na walang value sa isang column.

```sql
SELECT *
FROM students
WHERE city IS NULL;
```

Meaning: Kunin ang students na walang recorded city.

### IS NOT NULL

Ginagamit ang `IS NOT NULL` para maghanap ng records na may value sa isang column.

```sql
SELECT *
FROM students
WHERE city IS NOT NULL;
```

Meaning: Kunin ang students na may recorded city.

### Important: Huwag gamitin ang = NULL

Incorrect:

```sql
SELECT *
FROM students
WHERE city = NULL;
```

Correct:

```sql
SELECT *
FROM students
WHERE city IS NULL;
```

**Remember:**

| Operator | Meaning |
|---|---|
| IS NULL | Walang value |
| IS NOT NULL | May value |

---

## 07. Combining Multiple Conditions

Puwede nating pagsamahin ang iba't ibang SQL conditions para makagawa ng mas specific na queries.

Ginagamit natin ang:
- `AND`
- `OR`
- `NOT`
- Parentheses `()`

### Example 1: AND + OR

```sql
SELECT *
FROM students
WHERE course = 'BSCS'
AND age >= 20
OR grade >= 90;
```

Meaning:

Kunin ang students na:
- BSCS at age 20 pataas,
- O kaya may grade na 90 pataas.

### Example 2: Using Parentheses

```sql
SELECT *
FROM students
WHERE course = 'BSCS'
AND (age >= 20 OR grade >= 90);
```

Meaning:

Kunin ang BSCS students na:
- Age 20 pataas,
- O may grade na 90 pataas.

Mas controlled ang conditions dahil sa parentheses.

### Example 3: Multiple Conditions

```sql
SELECT *
FROM students
WHERE course IN ('BSCS', 'BSIT')
AND age BETWEEN 18 AND 22
AND city IS NOT NULL;
```

Meaning:

Kunin ang students na:
1. BSCS o BSIT ang course.
2. Age ay 18 hanggang 22.
3. May recorded city.

### Important: Operator Precedence

Sa SQL, generally nauuna ang:
1. Parentheses `()`
2. NOT
3. AND
4. OR

**Tip:** Gumamit ng parentheses kapag pinagsasama ang `AND` at `OR` para malinaw ang logic at maiwasan ang unexpected results.

---

## 08. CASE WHEN

Ang `CASE WHEN` ay ginagamit para gumawa ng conditional logic sa SQL.

Parang `if-else` statement sa programming languages tulad ng JavaScript, PHP, at Python.

### Basic Syntax

```sql
SELECT
    column_name,
    CASE
        WHEN condition THEN result
        WHEN condition THEN result
        ELSE default_result
    END AS new_column
FROM table_name;
```

Explanation:

- `CASE` = Start ng conditional statement.
- `WHEN` = Condition na iche-check.
- `THEN` = Result kapag true ang condition.
- `ELSE` = Default result kapag walang condition na true.
- `END` = End ng CASE statement.
- `AS` = Pangalan ng computed column.

### Example: Grade Classification

```sql
SELECT
    full_name,
    grade,
    CASE
        WHEN grade >= 90 THEN 'Excellent'
        WHEN grade >= 80 THEN 'Very Good'
        WHEN grade >= 75 THEN 'Passed'
        ELSE 'Failed'
    END AS remarks
FROM students;
```

Example Result:

| full_name | grade | remarks |
|---|---:|---|
| Ana Cruz | 95 | Excellent |
| Mark Reyes | 85 | Very Good |
| Lea Santos | 92 | Excellent |
| John Dela Cruz | 75 | Passed |
| Peter Garcia | 88 | Very Good |
| Maria Lopez | 65 | Failed |

### Example: Age Classification

```sql
SELECT
    full_name,
    age,
    CASE
        WHEN age >= 18 THEN 'Adult'
        ELSE 'Minor'
    END AS age_category
FROM students;
```

Meaning:

- Age 18 pataas = Adult.
- Below 18 = Minor.

### CASE with Multiple Conditions

```sql
SELECT
    full_name,
    age,
    course,
    CASE
        WHEN age >= 20 AND course = 'BSCS' THEN 'Senior CS Student'
        WHEN course = 'BSIT' THEN 'IT Student'
        ELSE 'Other Student'
    END AS student_category
FROM students;
```

**Remember:** Ang `CASE WHEN` ay useful kapag gusto mong mag-generate ng labels, categories, remarks, o classifications based sa conditions.

---

# Quick SQL Cheat Sheet

| Goal | SQL |
|---|---|
| Equal | `WHERE age = 20` |
| Not Equal | `WHERE age <> 20` |
| Greater Than | `WHERE age > 20` |
| Less Than | `WHERE age < 20` |
| Greater or Equal | `WHERE age >= 20` |
| Less or Equal | `WHERE age <= 20` |
| Both Conditions | `WHERE age >= 18 AND grade >= 75` |
| Either Condition | `WHERE course = 'BSCS' OR course = 'BSIT'` |
| Reverse Condition | `WHERE NOT course = 'BSCS'` |
| Range | `WHERE age BETWEEN 18 AND 20` |
| Included Values | `WHERE course IN ('BSCS', 'BSIT')` |
| Excluded Values | `WHERE course NOT IN ('BSCS', 'BSIT')` |
| Starts With | `WHERE full_name LIKE 'A%'` |
| Ends With | `WHERE full_name LIKE '%A'` |
| Contains | `WHERE full_name LIKE '%A%'` |
| One Character | `WHERE full_name LIKE '_A%'` |
| Empty Value | `WHERE city IS NULL` |
| Has Value | `WHERE city IS NOT NULL` |
| Conditional Result | `CASE WHEN condition THEN result END` |

---

# Combining Multiple Operators

Example ng mas advanced na query gamit ang Phase 1 at Phase 2:

```sql
SELECT
    full_name,
    course,
    age,
    grade,
    CASE
        WHEN grade >= 90 THEN 'Excellent'
        WHEN grade >= 75 THEN 'Passed'
        ELSE 'Failed'
    END AS remarks
FROM students
WHERE course IN ('BSCS', 'BSIT')
AND age BETWEEN 18 AND 22
AND city IS NOT NULL
ORDER BY grade DESC
LIMIT 5;
```

Explanation:

1. `SELECT` – Piliin ang columns.
2. `CASE WHEN` – Gumawa ng grade remarks.
3. `FROM` – Kunin ang data sa students table.
4. `IN` – BSCS o BSIT lang.
5. `BETWEEN` – Age 18 hanggang 22.
6. `IS NOT NULL` – Dapat may recorded city.
7. `ORDER BY` – Highest grade muna.
8. `LIMIT` – Maximum 5 records.

---

# Important Reminders

1. `AND` requires all conditions to be TRUE.
2. `OR` requires at least one condition to be TRUE.
3. `NOT` reverses a condition.
4. `BETWEEN` includes both boundary values.
5. `IN` checks values inside a list.
6. `LIKE` searches text patterns.
7. `%` means zero or more characters.
8. `_` means exactly one character.
9. Use `IS NULL`, not `= NULL`.
10. Use parentheses when combining complex conditions.
11. `CASE WHEN` works similarly to if-else statements.

