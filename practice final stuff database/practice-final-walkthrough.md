# ACIT 3910 Practice Final — Walkthrough

Values from your `practice quiz.pdf` (if you start a new session, the site gives you a new host name and key file, so use those instead):

| Item | Value |
|---|---|
| Host | `ubuntu@ec2-35-182-227-76.ca-central-1.compute.amazonaws.com` |
| Key (PuTTY) | `00d20f0f-64e1-4cf3-ad58-873200de5423.ppk` |
| MySQL root password | `Password` |
| Query to optimize | `select * from customer where email = 'a@a.net';` |
| View columns | `first_name, company, country` |
| View user | `Helen` |

There are 16 screenshots plus one `.txt` file. Take each one only at a step marked **SCREENSHOT**. Win+Shift+S opens the Snipping Tool. When you save, change "Save as type" to JPG, because it defaults to PNG.

PuTTY tips: highlighting text copies it, and **right-click pastes**. Pasting multi-line SQL into `mysql` works fine.

---

## Part 0 — Connect with PuTTY

1. Log in to http://onlinequiz.click and download the **`.ppk`** file (the Windows/PuTTY one, not `.pem`). Note where it saves (usually `Downloads`).
2. Open **PuTTY**.
3. **Session** page (the first page):
   - Host Name: `ubuntu@ec2-35-182-227-76.ca-central-1.compute.amazonaws.com`
   - Port: `22`
   - Connection type: **SSH**
4. In the left tree go to **Connection → SSH → Auth → Credentials**. Next to "Private key file for authentication" click **Browse…** and select the `.ppk` file.
5. Optional, to stop idle disconnects: **Connection** → "Seconds between keepalives" = `30`.
6. Go back to **Session**. Type a name such as `dbfinal` under "Saved Sessions" and click **Save**, so you don't have to redo this.
7. Click **Open**. On the "PuTTY Security Alert" click **Accept**.
8. You should get a prompt like `ubuntu@ip-...:~$`. No password is asked; the key logs you in.

Alternative (from PowerShell, in the folder with the key):

```text
putty -ssh ubuntu@ec2-35-182-227-76.ca-central-1.compute.amazonaws.com -i 00d20f0f-64e1-4cf3-ad58-873200de5423.ppk
```

For Section 2 you need a **second window**: right-click the PuTTY title bar and choose **Duplicate Session**.

Log in to MySQL:

```text
mysql -u root -p
```

Password: `Password`

---

## Section 1 — Optimize the Query (10)

```sql
USE business;
SHOW CREATE TABLE customer\G
```

Check that `email` is `varchar(...)`. If it is `text`, use the prefix-index version in Step 2. Also check for an existing index on `email`; there shouldn't be one.

### Step 1

```sql
EXPLAIN select * from customer where email = 'a@a.net';
```

Expected: `type` = `ALL`, `possible_keys` = `NULL`, `key` = `NULL`, `rows` ≈ 100,000 (a full table scan).

**SCREENSHOT:** `01_Unoptimized_Query.jpg`

### Step 2

```sql
ALTER TABLE customer ADD INDEX email_idx (email);
```

(Only if `email` is `TEXT`: `ALTER TABLE customer ADD INDEX email_idx (email(150));`)

### Step 3

```sql
EXPLAIN select * from customer where email = 'a@a.net';
```

Expected: `type` = `ref`, `possible_keys` and `key` = `email_idx`, `rows` = 1 (or very small).

**SCREENSHOT:** `02_Optimized_Query.jpg`

---

## Section 2 — Deadlock (5)

Use **two PuTTY windows**, both logged in with `mysql -u root -p`. Put them **side by side**, because the screenshot must show the commands from both windows plus the error.

First, in either window, check which tables are InnoDB. MyISAM tables have no row locks or transactions, so they can never deadlock. In the practice run only `tx_3` was InnoDB, and the columns were `tx_id`, `value`, `text`.

```sql
USE deadlock;
SELECT table_name, engine FROM information_schema.tables WHERE table_schema = 'deadlock';
SELECT * FROM tx_3;
```

Two mistakes to avoid. Both happened in the practice run:
- **Using a MyISAM table** (`tx_1`, `tx_2`, …): it never hangs and never deadlocks.
- **Skipping `START TRANSACTION;`**: each statement commits immediately (autocommit), so its locks are released right away and nothing hangs.

Also note that the id column is `tx_id`, not `id`. `WHERE id = 1` gives `ERROR 1054 Unknown column 'id'`.

Run `system clear` in both windows so the screenshot only shows the deadlock. Then run these **in this exact order**, switching windows as labeled:

| # | Window | Command |
|---|---|---|
| 1 | Window 1 | `USE deadlock;` |
| 2 | Window 2 | `USE deadlock;` |
| 3 | Window 1 | `START TRANSACTION;` |
| 4 | Window 1 | `UPDATE tx_3 SET value = 1111 WHERE tx_id = 1;` |
| 5 | Window 2 | `START TRANSACTION;` |
| 6 | Window 2 | `UPDATE tx_3 SET value = 2222 WHERE tx_id = 2;` |
| 7 | Window 1 | `UPDATE tx_3 SET value = 1112 WHERE tx_id = 2;` ← **hangs** (waiting on Window 2) |
| 8 | Window 2 | `UPDATE tx_3 SET value = 2223 WHERE tx_id = 1;` ← **deadlock** |

If the real final has a different InnoDB table, or a different id column name, substitute those names. The pattern stays the same: each window locks one row, then tries to lock the other window's row.

Do step 8 **within about 30 seconds** of step 7. If you wait more than 50 seconds you get `ERROR 1205 ... Lock wait timeout exceeded`, which is **not** a deadlock. If that happens, run `ROLLBACK;` in both windows and start over.

One window shows:

```text
ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
```

The other window's hanging statement finishes at the same moment.

**SCREENSHOT:** `03_Deadlock.jpg`. Both windows must be visible, showing every command and the ERROR 1213 line.

Then **end both transactions** (required by the exam):

```sql
ROLLBACK;
```

Run that in **both** windows. You can close Window 2 now.

---

## Section 3 — Summary Tables (20)

```sql
USE automobile;
DESCRIBE car_sale;
```

Find the **price column name**. The SQL below assumes it is `price`; if it's called something else (e.g. `sale_price`), substitute it.

### Step 1

```sql
CREATE TABLE car_sale_by_make_model (
  car_sale_by_make_model_id INT NOT NULL AUTO_INCREMENT,
  make VARCHAR(25) NOT NULL,
  model VARCHAR(500) NOT NULL,
  number_of_sales INT NOT NULL,
  average_price DECIMAL(14,4) NULL,
  PRIMARY KEY (car_sale_by_make_model_id)
);

DESCRIBE car_sale_by_make_model;
```

The `DESCRIBE` output should match the exam's table exactly (Null: NO, NO, NO, NO, YES; PRI and auto_increment on the id).

### Step 2

```sql
INSERT INTO car_sale_by_make_model (make, model, number_of_sales, average_price)
SELECT make, model, COUNT(*), AVG(price)
FROM car_sale
GROUP BY make, model;
```

Check it against the exam's example:

```sql
SELECT * FROM car_sale_by_make_model
WHERE model IN ('F-150', 'Silverado 1500');
```

Expected: Ford F-150 = 9124 sales, avg 22353.5461; Chevrolet Silverado 1500 = 5140 sales, avg 23328.9056.

### Step 3

Run the original base-table query once so you can compare:

```sql
SELECT make, count(*)
FROM car_sale
GROUP BY make
ORDER BY count(*) DESC;
```

Now run the summary-table version. You **SUM** the stored counts; `COUNT(*)` would only count summary rows:

```sql
SELECT make, SUM(number_of_sales)
FROM car_sale_by_make_model
GROUP BY make
ORDER BY SUM(number_of_sales) DESC;
```

The top rows should be ford 63196, chevrolet 49450, toyota 30808, honda 19292, jeep 17502, nissan 17161 …

**SCREENSHOT:** `04_Summary_Table_Query.jpg`. Show the query and the result set. Maximize the PuTTY window so as much as possible fits.

### Step 4 — Reduction factor

```sql
SELECT COUNT(*) FROM car_sale;
SELECT COUNT(*) FROM car_sale_by_make_model;
```

Practice-run results: `car_sale` = 359,744 rows and `car_sale_by_make_model` = 4,091 rows.

Create `05_Reduction_Factor.txt` on your PC (Notepad) using the template. Base ÷ summary, rounded to 1 decimal (359,744 ÷ 4,091 = 87.9355…):

```text
Summary Table Name: car_sale_by_make_model
Base Table/Query Rows: 359,744 rows
Summary Table Rows: 4,091 rows
Reduction Factor: 359,744 / 4,091 = 87.9:1
```

If your counts on the real final are different, use them in the same format. Format example from your Assignment 3: `380,164 / 1,600 = 237.6:1`

**SUBMIT FILE:** `05_Reduction_Factor.txt`

---

## Section 4 — View and User Access (15)

### Step 1 (as root)

```sql
USE business;

CREATE VIEW recent_customers AS
SELECT first_name, company, country
FROM customer
ORDER BY created_date DESC
LIMIT 10;

SHOW CREATE VIEW recent_customers \G
```

**SCREENSHOT:** `06_Show_Create_View.jpg`

### Steps 2 and 3 (still as root)

MySQL user names are case-sensitive, so use `Helen` exactly as the site shows it.

```sql
CREATE USER 'Helen'@'localhost' IDENTIFIED BY 'Password';

CREATE ROLE 'viewers';
GRANT SELECT ON business.recent_customers TO 'viewers';
GRANT 'viewers' TO 'Helen'@'localhost';
SET DEFAULT ROLE 'viewers' TO 'Helen'@'localhost';
```

`SET DEFAULT ROLE` is required. Without it the role is **not active** when Helen logs in, and her `SELECT` on the view fails.

### Step 4 — Log in as Helen

```sql
exit
```

```text
mysql -u Helen -p
```

Password: `Password`

```sql
SHOW GRANTS;
```

You should see `GRANT USAGE ON *.* TO `Helen`@`localhost`` and `GRANT `viewers`@`%` TO `Helen`@`localhost``.

**SCREENSHOT:** `07_Show_Grants.jpg`

### Step 5 (still as Helen)

```sql
USE business;
SELECT * FROM recent_customers;
SELECT * FROM customer;
```

The first query returns 10 rows. The second fails with:

```text
ERROR 1142 (42000): SELECT command denied to user 'Helen'@'localhost' for table 'customer'
```

**SCREENSHOT:** `08_Proper_Access.jpg`. Show both SELECTs, the 10 rows, and the ERROR 1142.

```sql
exit
```

---

## Section 5 — Backup and Recovery (15)

### Step 1

```text
mysql -u root -p
```

```sql
USE business;
SELECT count(*), now() from customer;
```

Remember this count (it should be 100000).

**SCREENSHOT:** `09_Data_Before.jpg`

While you're still in mysql, turn on `local_infile`. `loadDump` needs it in Step 4.

```sql
SET GLOBAL local_infile = 1;
exit
```

### Step 2 — Backup with mysqlsh

At the Linux prompt:

```text
mysqlsh root@localhost --js
```

Enter `Password`. If it asks to save the password, answer `N`. At the `MySQL JS >` prompt:

```js
util.dumpInstance("~/Backups", {"includeSchemas": ["business"]})
```

Wait until it prints `Dump duration` / `Total duration`. Then quit mysqlsh:

```text
\q
```

The `~/Backups` folder must **not** exist before the dump. If an attempt fails halfway, run `rm -rf ~/Backups` and run the dump again.

At the Linux prompt:

```text
ls -altFh ~/Backups
head -n 15 ~/Backups/@.json
```

**SCREENSHOT:** `10_Database_Backup.jpg`. Show both commands and their output.

### Step 3 — Destroy the data

```text
mysql -u root -p
```

```sql
USE business;
DELETE from customer;
SELECT count(*), now() from customer;
```

Expected: `Query OK, 100000 rows affected`, then count = 0.

**SCREENSHOT:** `11_Data_Destroyed.jpg`

```sql
exit
```

### Step 4 — Restore only the customer data

The `customer` table still exists; it's only empty. So load **data only** (`loadDdl: false`) and **only that table** (`includeTables`). Without `includeTables` it would try to reload every business table and duplicate their rows.

```text
mysqlsh root@localhost --js
```

```js
util.loadDump("~/Backups", {"includeTables": ["business.customer"], "loadDdl": false, "loadData": true})
```

```text
\q
```

Possible errors:
- `local_infile ... must be set to ON`: in mysql run `SET GLOBAL local_infile = 1;` and retry.
- Complaint that the dump was already loaded or partially loaded: add `"resetProgress": true` to the options.
- Complaint about duplicate or existing objects: add `"ignoreExistingObjects": true` to the options.

Then:

```text
mysql -u root -p
```

```sql
SET GLOBAL local_infile = 0;
USE business;
SELECT count(*), now() from customer;
```

The count must equal the Step 1 count (100000).

**SCREENSHOT:** `12_Data_After.jpg`

---

## Section 6 — Functions and Triggers (30)

### Look at the file first

At the **Linux** prompt (`exit` mysql if needed):

```text
head -n 5 ~/guests.txt
wc -l ~/guests.txt
grep -c '^#' ~/guests.txt
file ~/guests.txt
```

What the practice run's file looked like:

```text
# Data generated randomly from Mockaroo.com
# The data presented is entirely fictional. Any resemblance ... (one long line)
# email, first_name, last_name, ip_address, birth_date
"kbowater0@yelp.com","Kass","Bowater","119.120.86.222","2004-11-28"
"dpren1@hud.gov","Danny","Pren","146.32.176.84","2010-03-18"
```

There are four things to notice:
1. **3 comment lines at the top** that start with `#`, so you need `IGNORE 3 LINES`. `grep -c '^#'` should print `3`, which confirms there are no other comment lines further down.
2. **Column order is different from the table**: `email` comes first, and there's an extra `ip_address` column that the table doesn't have. You read it into a throwaway variable, `@ip_address`.
3. **Comma-separated, with every value in double quotes**, so you need `OPTIONALLY ENCLOSED BY '"'`.
4. **Dates are already `YYYY-MM-DD`**, so no `STR_TO_DATE` is needed.

`wc -l` printed `2843`. Take away the 3 comment lines and you should import **2840 rows**. `grep -c '^#'` printed `3`. `file` printed `ASCII text, with CRLF line terminators`, so the file has **Windows line endings** and you must use `LINES TERMINATED BY '\r\n'`. With plain `'\n'`, a hidden `\r` stays stuck to the end of every `birth_date` value, which causes date warnings or errors.

### Steps 1 and 2

Start mysql with local infile enabled on the **client** side:

```text
mysql --local-infile=1 -u root -p
```

```sql
CREATE DATABASE invitation;
USE invitation;

CREATE TABLE guest (
  guest_id INT NOT NULL AUTO_INCREMENT,
  first_name VARCHAR(50) NOT NULL,
  last_name VARCHAR(50) NOT NULL,
  email VARCHAR(150) NOT NULL,
  birth_date DATE NOT NULL,
  PRIMARY KEY (guest_id)
);

DESCRIBE guest;
```

### Step 3 — Import

Enable on the **server** side as well:

```sql
SET GLOBAL local_infile = 1;
```

For the practice run's file:

```sql
LOAD DATA LOCAL INFILE '/home/ubuntu/guests.txt'
INTO TABLE guest
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 3 LINES
(email, first_name, last_name, @ip_address, birth_date);
```

The list in brackets maps the file's columns to the table **in the file's order**. `@ip_address` is a user variable that's never used, so the IP address is simply thrown away. `guest_id` isn't in the list, so AUTO_INCREMENT fills it in.

Expected output: `Query OK, 2840 rows affected` and `Records: 2840  Deleted: 0  Skipped: 0  Warnings: 0`.

If the real final's file is different, adjust it:
- **Tab-separated:** `FIELDS TERMINATED BY '\t'`
- **Different number of comment or header lines:** change the number in `IGNORE n LINES`
- **Different column order:** list the columns in the order they appear in the file. Use an `@variable` for any column that isn't in the table.
- **Different date format**, e.g. `03/25/1990`: read it into a variable and convert it:
  ```sql
  (email, first_name, last_name, @ip_address, @bd)
  SET birth_date = STR_TO_DATE(@bd, '%m/%d/%Y');
  ```
- **Unix line endings** (`file` doesn't say CRLF): `LINES TERMINATED BY '\n'`

Check that it worked, then turn local_infile back off:

```sql
SHOW WARNINGS;
SELECT * FROM guest LIMIT 3;
SET GLOBAL local_infile = 0;
```

Check that `email`, `first_name` and `last_name` landed in the right columns, and that `birth_date` isn't `0000-00-00`. If anything went wrong, run `TRUNCATE TABLE guest;`, fix the statement, and run it again. TRUNCATE also resets `guest_id` back to 1.

Possible errors:
- `ERROR 3948 Loading local data is disabled`: either `SET GLOBAL local_infile = 1;` wasn't run, or mysql wasn't started with `--local-infile=1`. Exit and restart it with `mysql --local-infile=1 -u root -p`.
- `ERROR 1406 Data too long` or `Incorrect date value`: the column list is in the wrong order.

### Step 4

```sql
SELECT count(*), @@server_uuid
FROM guest;

SELECT *, @@server_uuid
FROM guest
ORDER BY guest_id
LIMIT 5;
```

**SCREENSHOT:** `13_Imported_Data.jpg`

### Step 5 — Stored function

```sql
exit
```

```text
nano ~/function.sql
```

Paste this in (right-click), then press Ctrl+O, Enter, Ctrl+X:

```sql
USE invitation;

DROP FUNCTION IF EXISTS generations;

DELIMITER $$
CREATE FUNCTION generations(p_birth_date DATE)
RETURNS VARCHAR(20)
DETERMINISTIC
BEGIN
  DECLARE birth_year INT;
  SET birth_year = YEAR(p_birth_date);

  IF birth_year BETWEEN 1946 AND 1964 THEN
    RETURN 'Boomer';
  ELSEIF birth_year BETWEEN 1965 AND 1979 THEN
    RETURN 'Gen X';
  ELSEIF birth_year BETWEEN 1980 AND 1994 THEN
    RETURN 'Millennial';
  ELSEIF birth_year BETWEEN 1995 AND 2009 THEN
    RETURN 'Gen Z';
  ELSEIF birth_year BETWEEN 2010 AND 2024 THEN
    RETURN 'Gen Alpha';
  ELSE
    RETURN NULL;
  END IF;
END$$
DELIMITER ;
```

`DETERMINISTIC` is required. With binary logging on (the default in MySQL 8), MySQL rejects a function that isn't declared DETERMINISTIC, NO SQL, or READS SQL DATA. `DELIMITER $$` stops the `;` characters inside the body from ending the CREATE early.

Run the file:

```text
mysql -u root -p
```

```sql
SOURCE /home/ubuntu/function.sql
SELECT generations("2000-01-01");
```

Expected: `Gen Z`.

### Step 6

```sql
SELECT generations("1964-01-01"), generations("1979-01-01"),
generations("1994-01-01"), generations("2009-01-01"),
generations("2010-01-01") \G

SELECT routine_name, routine_schema, @@server_uuid
FROM information_schema.routines
WHERE routine_schema = 'invitation';
```

Expected: Boomer, Gen X, Millennial, Gen Z, Gen Alpha, then one row for `generations` in `invitation`.

**SCREENSHOT:** `14_Guest_Generation_Function.jpg`

### Steps 7 and 8

```sql
USE invitation;

ALTER TABLE guest ADD COLUMN generation VARCHAR(20) NULL;

UPDATE guest SET generation = generations(birth_date);
```

### Step 9

```sql
SELECT generation, count(*), min(year(birth_date)),
max(year(birth_date))
FROM guest
GROUP BY generation
ORDER BY min(year(birth_date));
```

Each generation's min/max years should fall inside its range. A `NULL` row only shows up if some guests were born outside 1946–2024.

**SCREENSHOT:** `15_Guest_Generation_Updated.jpg`

### Step 10 — Triggers

```sql
exit
```

```text
nano ~/triggers.sql
```

```sql
USE invitation;

DROP TRIGGER IF EXISTS guest_before_insert;
DROP TRIGGER IF EXISTS guest_before_update;

DELIMITER $$
CREATE TRIGGER guest_before_insert
BEFORE INSERT ON guest
FOR EACH ROW
BEGIN
  SET NEW.generation = generations(NEW.birth_date);
END$$

CREATE TRIGGER guest_before_update
BEFORE UPDATE ON guest
FOR EACH ROW
BEGIN
  SET NEW.generation = generations(NEW.birth_date);
END$$
DELIMITER ;
```

These have to be **BEFORE** triggers, because you can only change `NEW.` values before the row is written. You need **both** an INSERT and an UPDATE trigger, so the column stays right when a row is added *or* changed.

```text
mysql -u root -p
```

```sql
SOURCE /home/ubuntu/triggers.sql
SHOW TRIGGERS FROM invitation;
```

### Step 11 — Test

```sql
USE invitation;

INSERT INTO guest (first_name, last_name, email, birth_date)
VALUES ("test1", "test1", "test@b.ca", "1990-01-01");
INSERT INTO guest (first_name, last_name, email, birth_date)
VALUES ("test2", "test2", "test2@b.ca", "2000-01-01");
UPDATE guest SET birth_date = "2023-01-01" WHERE email = "test2@b.ca";

SELECT *
FROM guest
WHERE substring_index(email, '@', -1) = "b.ca";
```

Expected: test1 → `Millennial`. test2 → `Gen Alpha`: it was inserted as Gen Z, and the UPDATE trigger changed it when birth_date became 2023.

**SCREENSHOT:** `16_New_Guests_Generations.jpg`. Show the 2 INSERTs, the UPDATE, the SELECT, and its result.

Done.
