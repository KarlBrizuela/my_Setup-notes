# Phase 8 – SQL Transactions, Stored Procedures, Triggers, and Events

## Lesson Roadmap

| Lesson | Topic |
|---|---|
| 01 | Understanding Transactions |
| 02 | COMMIT |
| 03 | ROLLBACK |
| 04 | SAVEPOINT |
| 05 | ACID Properties |
| 06 | Stored Procedures |
| 07 | Parameters in Stored Procedures |
| 08 | SQL Variables |
| 09 | Triggers |
| 10 | Database Events |

---

# 01 – Understanding Transactions

## What is a Transaction?

Ang **Transaction** ay isang group of SQL operations na tinatrato bilang isang single unit of work.

Ibig sabihin, kapag maraming SQL statements ang kailangan para matapos ang isang task, puwede silang pagsamahin sa isang transaction.

### Simple Analogy

Imagine na nag-transfer ka ng ₱1,000 mula sa Account A papunta sa Account B.

Dalawang importanteng operation ang kailangang mangyari:

1. Mabawasan ng ₱1,000 ang Account A.
2. Madagdagan ng ₱1,000 ang Account B.

Paano kung nabawasan na ang Account A pero nagkaroon ng error bago madagdagan ang Account B?

Magkakaroon ng problema sa balance.

Dito pumapasok ang **Transaction**. Tinitiyak nito na parehong successful ang operations o walang pagbabago kung magkaroon ng failure.

## Basic Transaction Syntax

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 2;

COMMIT;
```

### Explanation

- `START TRANSACTION` – Sinisimulan ang transaction.
- First `UPDATE` – Binabawasan ang balance ng Account A.
- Second `UPDATE` – Dinadagdagan ang balance ng Account B.
- `COMMIT` – Kinukumpirma at sine-save ang changes.

**Important:** Ang example ay gumagamit ng `accounts` table na may `account_id` at `balance` columns.

## Key Takeaway

Ang transaction ay ginagamit kapag kailangan mong siguraduhin na magkakasamang magtatagumpay ang related database operations.

---

# 02 – COMMIT

## What is COMMIT?

Ang `COMMIT` ay ginagamit para permanenteng i-save ang mga pagbabago sa loob ng isang transaction.

Kapag nag-COMMIT ka, hindi na basta-basta maibabalik ng ordinaryong `ROLLBACK` ang changes na iyon.

## Syntax

```sql
START TRANSACTION;

UPDATE employees
SET salary = 30000
WHERE employee_id = 1;

COMMIT;
```

### Explanation

1. Sinimulan ang transaction.
2. Binago ang salary ng employee.
3. Ginamit ang `COMMIT` para i-save ang pagbabago.

### Example

Before:

| employee_id | name | salary |
|---|---|---:|
| 1 | Juan | 25000 |

SQL:

```sql
START TRANSACTION;

UPDATE employees
SET salary = 30000
WHERE employee_id = 1;

COMMIT;
```

After:

| employee_id | name | salary |
|---|---|---:|
| 1 | Juan | 30000 |

## Remember

- `COMMIT` = Save changes.
- Ginagamit ito kapag successful ang lahat ng operations.
- Pagkatapos ng COMMIT, hindi na maa-undo ng ordinaryong ROLLBACK ang transaction.

---

# 03 – ROLLBACK

## What is ROLLBACK?

Ang `ROLLBACK` ay ginagamit para kanselahin ang mga hindi pa na-commit na changes sa isang transaction.

Parang Undo button ito para sa current transaction.

## Syntax

```sql
START TRANSACTION;

UPDATE employees
SET salary = 50000
WHERE employee_id = 1;

ROLLBACK;
```

### Explanation

1. Sinimulan ang transaction.
2. Pansamantalang binago ang salary.
3. Ginamit ang `ROLLBACK`.
4. Ibinalik ang data sa dating state bago nagsimula ang transaction.

### Example

Before:

| employee_id | name | salary |
|---|---|---:|
| 1 | Juan | 25000 |

SQL:

```sql
START TRANSACTION;

UPDATE employees
SET salary = 50000
WHERE employee_id = 1;

ROLLBACK;
```

After:

| employee_id | name | salary |
|---|---|---:|
| 1 | Juan | 25000 |

## COMMIT vs ROLLBACK

| COMMIT | ROLLBACK |
|---|---|
| Sine-save ang changes | Kinakansela ang uncommitted changes |
| Kinukumpirma ang transaction | Binabalik ang transaction sa previous state |
| Ginagamit kapag successful | Ginagamit kapag may kailangang i-cancel |

## Remember

Ang `ROLLBACK` ay hindi universal Undo button. Hindi nito basta maibabalik ang changes na na-commit na.

---

# 04 – SAVEPOINT

## What is SAVEPOINT?

Ang `SAVEPOINT` ay ginagamit para gumawa ng checkpoint sa loob ng isang transaction.

Hindi mo kailangang i-ROLLBACK ang buong transaction. Puwede kang bumalik sa isang specific savepoint.

### Simple Analogy

Imagine na gumagawa ka ng document:

- Step 1: Nag-type ka ng title.
- Step 2: Naglagay ka ng paragraph.
- Step 3: Nagdagdag ka ng incorrect information.

Kung may savepoint ka pagkatapos ng Step 2, puwede kang bumalik doon nang hindi inuulit ang lahat.

## Syntax

```sql
START TRANSACTION;

INSERT INTO employees (name, salary)
VALUES ('Juan', 25000);

SAVEPOINT first_save;

INSERT INTO employees (name, salary)
VALUES ('Pedro', 30000);

ROLLBACK TO SAVEPOINT first_save;

COMMIT;
```

### Explanation

1. Sinimulan ang transaction.
2. Nag-insert ng Juan.
3. Gumawa ng savepoint na `first_save`.
4. Nag-insert ng Pedro.
5. Bumalik sa `first_save`.
6. Nag-COMMIT.

### Expected Result

| name | salary |
|---|---:|
| Juan | 25000 |

Hindi naisasama si Pedro dahil nag-ROLLBACK tayo sa savepoint na ginawa bago siya i-insert.

## Additional Commands

```sql
SAVEPOINT checkpoint_one;

ROLLBACK TO SAVEPOINT checkpoint_one;
```

Sa MySQL, puwede ring alisin ang savepoint gamit ang:

```sql
RELEASE SAVEPOINT checkpoint_one;
```

## Remember

- `SAVEPOINT` = Gumawa ng checkpoint.
- `ROLLBACK TO SAVEPOINT` = Bumalik sa checkpoint.
- `COMMIT` = I-save ang buong transaction.

---

# 05 – ACID Properties

## What is ACID?

Ang **ACID** ay apat na importanteng properties na tumutulong para maging reliable ang database transactions.

ACID stands for:

1. Atomicity
2. Consistency
3. Isolation
4. Durability

## 1. Atomicity

**Meaning:** All or Nothing.

Either successful ang buong transaction o walang maiiwang partial changes.

Example:

Sa bank transfer, kailangang parehong mangyari ang deduction at addition.

Hindi dapat mabawasan ang Account A kung hindi naman nadagdagan ang Account B.

## 2. Consistency

**Meaning:** Valid dapat ang database bago at pagkatapos ng transaction.

Dapat nasusunod pa rin ang database rules at constraints.

Example:

Kung may rule na hindi puwedeng maging negative ang account balance, dapat hindi ito malabag ng transaction.

## 3. Isolation

**Meaning:** Ang concurrent transactions ay hindi dapat basta makagulo sa isa't isa.

Kapag maraming users ang sabay-sabay na gumagamit ng database, dapat kontrolado kung paano nakikita at naaapektuhan ng transactions ang data ng isa't isa.

Example:

Dalawang users ang sabay na bumibili ng item na limitado ang stock. Kailangan ng database ng tamang concurrency control para hindi magkaroon ng incorrect stock values.

## 4. Durability

**Meaning:** Kapag successful na ang COMMIT, dapat manatili ang changes kahit magkaroon ng system restart o crash, ayon sa durability guarantees ng database system.

Example:

Nag-commit ka ng payment record. Kahit mag-restart ang database server, dapat hindi basta mawala ang committed record.

## ACID Summary

| Property | Meaning | Simple Idea |
|---|---|---|
| Atomicity | All or Nothing | Buo o walang transaction |
| Consistency | Valid database state | Nasusunod ang rules |
| Isolation | Controlled concurrent transactions | Hindi nagkakagulo ang transactions |
| Durability | Committed data persists | Hindi basta nawawala ang saved data |

## Remember

Ang ACID properties ay foundation ng reliable database transactions.

---

# 06 – Stored Procedures

## What is a Stored Procedure?

Ang **Stored Procedure** ay isang collection ng SQL statements na sine-save sa database para puwede itong tawagin at gamitin ulit.

Parang reusable function sa programming.

### Simple Analogy

Imagine na may ginagawa kang task araw-araw:

1. Kunin ang employee records.
2. I-filter ang active employees.
3. I-display ang result.

Sa halip na isulat ulit ang SQL statements sa bawat pagkakataon, puwede kang gumawa ng stored procedure.

## MySQL Syntax

```sql
DELIMITER //

CREATE PROCEDURE GetEmployees()
BEGIN
    SELECT *
    FROM employees;
END //

DELIMITER ;
```

### Explanation

- `DELIMITER //` – Pansamantalang binabago ang statement delimiter sa MySQL client.
- `CREATE PROCEDURE` – Gumagawa ng stored procedure.
- `GetEmployees()` – Pangalan ng procedure.
- `BEGIN` at `END` – Naglalagay ng SQL statements sa loob ng procedure.
- `DELIMITER ;` – Ibinabalik ang normal delimiter.

## How to Call a Stored Procedure

```sql
CALL GetEmployees();
```

Kapag tinawag mo ito, mae-execute ang SQL statements sa loob ng procedure.

## Why Use Stored Procedures?

- Reusable SQL code.
- Mas organized ang database operations.
- Puwedeng mag-encapsulate ng business logic.
- Puwedeng kontrolin ang database access through permissions.

## Remember

Ang stored procedure ay parang function na naka-store sa database.

**Note:** Ang syntax ng stored procedures ay nagkakaiba depende sa database system. Ang examples dito ay para sa MySQL.

---

# 07 – Parameters in Stored Procedures

## What are Parameters?

Ang **Parameters** ay ginagamit para makapagpasa ng values papunta sa stored procedure o makakuha ng values mula rito.

Sa MySQL, may tatlong common parameter modes:

1. IN
2. OUT
3. INOUT

## 1. IN Parameter

Ang `IN` ay ginagamit para magpasa ng input value sa stored procedure.

### Example

```sql
DELIMITER //

CREATE PROCEDURE GetEmployeeById(IN emp_id INT)
BEGIN
    SELECT *
    FROM employees
    WHERE employee_id = emp_id;
END //

DELIMITER ;
```

Call:

```sql
CALL GetEmployeeById(1);
```

Explanation:

Ang `1` ang ipinasa nating value sa `emp_id`.

## 2. OUT Parameter

Ang `OUT` ay ginagamit para mag-return ng value sa pamamagitan ng output parameter.

### Example

```sql
DELIMITER //

CREATE PROCEDURE CountEmployees(OUT total INT)
BEGIN
    SELECT COUNT(*)
    INTO total
    FROM employees;
END //

DELIMITER ;
```

Call:

```sql
CALL CountEmployees(@employee_total);

SELECT @employee_total;
```

Explanation:

- Kinukuha ng procedure ang total number of employees.
- Inilalagay ang result sa `total`.
- Ibinabalik ang value sa MySQL session variable na `@employee_total`.

## 3. INOUT Parameter

Ang `INOUT` ay ginagamit kapag ang parameter ay parehong input at output.

### Example

```sql
DELIMITER //

CREATE PROCEDURE AddBonus(INOUT amount DECIMAL(10,2))
BEGIN
    SET amount = amount + 1000;
END //

DELIMITER ;
```

Call:

```sql
SET @bonus = 5000;

CALL AddBonus(@bonus);

SELECT @bonus;
```

Expected result:

| @bonus |
|---:|
| 6000.00 |

Explanation:

- Initial value: 5000.
- Dinagdagan ng 1000.
- New value: 6000.

## Parameter Summary

| Parameter | Purpose |
|---|---|
| IN | Nagpapasa ng input |
| OUT | Naglalabas ng output |
| INOUT | Input at output |

## Remember

- `IN` = Input.
- `OUT` = Output.
- `INOUT` = Both.

---

# 08 – SQL Variables

## What are SQL Variables?

Ang **Variables** ay ginagamit para mag-store ng temporary values na puwedeng gamitin sa SQL statements.

Parang variables sa programming languages gaya ng JavaScript, PHP, at Python.

## MySQL User-Defined Variables

Sa MySQL, ang user-defined variables ay nagsisimula sa `@`.

### Example

```sql
SET @employee_name = 'Juan';

SELECT @employee_name;
```

Expected result:

| @employee_name |
|---|
| Juan |

## Numeric Variable

```sql
SET @price = 1000;
SET @quantity = 5;

SELECT @price * @quantity AS total;
```

Expected result:

| total |
|---:|
| 5000 |

## Local Variables in Stored Procedures

Puwede ring gumamit ng local variables sa loob ng stored procedures.

### Example

```sql
DELIMITER //

CREATE PROCEDURE CalculateTotal()
BEGIN
    DECLARE price DECIMAL(10,2);
    DECLARE quantity INT;

    SET price = 1000;
    SET quantity = 5;

    SELECT price * quantity AS total;
END //

DELIMITER ;
```

Call:

```sql
CALL CalculateTotal();
```

Expected result:

| total |
|---:|
| 5000.00 |

## Difference Between User-Defined and Local Variables

| User-Defined Variable | Local Variable |
|---|---|
| Starts with `@` | Walang `@` |
| Example: `@price` | Example: `price` |
| Available within the current MySQL session | Available within its declared routine or block scope |
| Can be assigned using `SET` | Declared using `DECLARE` |

## Remember

Sa MySQL:

- `@variable` = User-defined session variable.
- `DECLARE variable` = Local variable inside a stored program.

---

# 09 – Triggers

## What is a Trigger?

Ang **Trigger** ay isang SQL program na automatically na-e-execute kapag may specific event na nangyari sa isang table.

Hindi mo kailangang tawagin manually tulad ng stored procedure.

### Simple Analogy

Imagine na may attendance system:

Kapag may employee na nag-time in, automatic na nagre-record ang system ng attendance log.

Ganoon ang concept ng trigger: may event na nangyari, kaya automatic na may corresponding action.

## Common Trigger Events

Sa MySQL, ang common table trigger events ay:

- INSERT
- UPDATE
- DELETE

## MySQL Trigger Syntax

```sql
DELIMITER //

CREATE TRIGGER before_employee_insert
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    SET NEW.name = TRIM(NEW.name);
END //

DELIMITER ;
```

### Explanation

- `CREATE TRIGGER` – Gumagawa ng trigger.
- `BEFORE INSERT` – Tatakbo bago mag-insert ng record.
- `ON employees` – Para sa employees table.
- `FOR EACH ROW` – I-e-execute para sa bawat affected row.
- `NEW.name` – Bagong value ng name na ipapasok.
- `TRIM()` – Tinatanggal ang extra spaces sa simula at dulo.

## BEFORE and AFTER

May dalawang common timing:

| Timing | Meaning |
|---|---|
| BEFORE | Bago mangyari ang INSERT, UPDATE, o DELETE |
| AFTER | Pagkatapos mangyari ang INSERT, UPDATE, o DELETE |

## Example: AFTER INSERT Trigger

Assume na may `employee_logs` table:

```sql
CREATE TABLE employee_logs (
    log_id INT AUTO_INCREMENT PRIMARY KEY,
    employee_name VARCHAR(100),
    action_name VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Trigger:

```sql
DELIMITER //

CREATE TRIGGER after_employee_insert
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_logs (employee_name, action_name)
    VALUES (NEW.name, 'INSERT');
END //

DELIMITER ;
```

Kapag nag-insert ka sa employees table:

```sql
INSERT INTO employees (name, salary)
VALUES ('Pedro', 25000);
```

Automatic ding magkakaroon ng log record sa `employee_logs`.

## OLD and NEW

Sa MySQL triggers:

| Keyword | Meaning |
|---|---|
| NEW | New row values |
| OLD | Existing or previous row values |

General usage:

- INSERT – `NEW`
- UPDATE – `OLD` at `NEW`
- DELETE – `OLD`

## Remember

- Trigger = Automatic execution.
- Stored Procedure = Manually called using `CALL`.
- Trigger = Activated by a specified database event.

---

# 10 – Database Events

## What are Database Events?

Ang **Database Event** ay isang scheduled task na awtomatikong ine-execute ng database sa isang specific time o interval.

Sa MySQL, ginagamit ang Event Scheduler para dito.

### Simple Analogy

Imagine na may automatic cleanup task ang system mo.

Gusto mong tanggalin ang expired records every day at midnight.

Instead na mano-mano mong patakbuhin ang SQL query araw-araw, puwede kang gumawa ng scheduled database event.

## MySQL Event Syntax

```sql
CREATE EVENT delete_old_logs
ON SCHEDULE EVERY 1 DAY
DO
    DELETE FROM employee_logs
    WHERE created_at < NOW() - INTERVAL 30 DAY;
```

### Explanation

- `CREATE EVENT` – Gumagawa ng scheduled event.
- `delete_old_logs` – Pangalan ng event.
- `ON SCHEDULE EVERY 1 DAY` – Tatakbo every day.
- `DO` – SQL statement na ie-execute.
- `DELETE` – Tinatanggal ang logs na mas matanda sa 30 days.

## One-Time Scheduled Event

Puwede ring mag-schedule ng event na isang beses lang tatakbo.

```sql
CREATE EVENT one_time_cleanup
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 1 DAY
DO
    DELETE FROM employee_logs
    WHERE action_name = 'OLD';
```

## Enabling the MySQL Event Scheduler

Para gumana ang scheduled events, kailangang enabled ang Event Scheduler.

Check:

```sql
SHOW VARIABLES LIKE 'event_scheduler';
```

Enable (kung may permission ka):

```sql
SET GLOBAL event_scheduler = ON;
```

**Note:** Ang `SET GLOBAL` ay nangangailangan ng appropriate privileges. Ang persistent configuration ay depende sa MySQL server setup.

## Stored Procedure vs Trigger vs Event

| Feature | How It Runs | Example |
|---|---|---|
| Stored Procedure | Manually called | `CALL GetEmployees()` |
| Trigger | Automatically after/before table operation | After INSERT |
| Event | Automatically based on schedule | Every day at midnight |

## Remember

- Stored Procedure = Reusable SQL program.
- Trigger = Automatic action caused by a table operation.
- Event = Scheduled automatic task.

---

# Final Summary – Phase 8

| Lesson | Important Concept |
|---|---|
| 01 – Transactions | Group of SQL operations treated as one unit |
| 02 – COMMIT | Saves transaction changes |
| 03 – ROLLBACK | Cancels uncommitted changes |
| 04 – SAVEPOINT | Creates a checkpoint |
| 05 – ACID | Reliability properties of transactions |
| 06 – Stored Procedures | Reusable SQL programs |
| 07 – Parameters | IN, OUT, INOUT |
| 08 – SQL Variables | Stores temporary values |
| 09 – Triggers | Automatically executes on table events |
| 10 – Database Events | Executes SQL on a schedule |

## Important SQL Commands to Remember

```sql
-- Transactions
START TRANSACTION;
COMMIT;
ROLLBACK;
SAVEPOINT checkpoint_name;
ROLLBACK TO SAVEPOINT checkpoint_name;

-- Stored Procedures
CALL procedure_name();

-- Variables
SET @variable_name = value;

-- Triggers
CREATE TRIGGER trigger_name
BEFORE INSERT ON table_name
FOR EACH ROW
BEGIN
    -- SQL statements
END;

-- Events
CREATE EVENT event_name
ON SCHEDULE EVERY 1 DAY
DO
    -- SQL statement
;
```

## Important Notes

1. Ang transaction examples ay nangangailangan ng database engine at tables na sumusuporta sa transactions. Sa MySQL, commonly ginagamit ang InnoDB.
2. Ang stored procedure, trigger, event, variable, at delimiter syntax sa reviewer na ito ay primarily for MySQL.
3. May differences ang syntax ng MySQL, PostgreSQL, SQL Server, at SQLite.
4. Mag-ingat sa `DELETE`, `UPDATE`, at scheduled events dahil puwede silang makaapekto sa maraming records.
5. Subukan muna ang SQL statements sa practice database bago gamitin sa production.

---

**End of Phase 8 – SQL Transactions, Stored Procedures, Triggers, and Events**