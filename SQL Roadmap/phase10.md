# Phase 10 – SQL Integration with PHP and Laravel

## Lesson Roadmap

| Lesson | Topic |
|---|---|
| 01 | MySQL with PHP |
| 02 | Connecting Laravel to MySQL |
| 03 | Laravel Migrations |
| 04 | Laravel Seeders and Factories |
| 05 | Laravel Query Builder |
| 06 | Eloquent Relationships |
| 07 | Raw SQL Queries in Laravel |
| 08 | Database Transactions in Laravel |
| 09 | SQL Security and SQL Injection |
| 10 | Database Backup and Restore |

---

# 01 – MySQL with PHP

## What is MySQL with PHP?

Ang **MySQL with PHP** ay combination ng dalawang technologies na ginagamit sa web development.

- **PHP** – Server-side programming language na ginagamit para gumawa ng backend logic.
- **MySQL** – Relational database management system na ginagamit para mag-store at mag-manage ng data.

Magkasama silang ginagamit para makagawa ng dynamic websites at web applications.

### Simple Analogy

Imagine na may registration form ang website mo.

1. Ang HTML ang nagpapakita ng registration form.
2. Ang PHP ang nagpo-process ng information.
3. Ang MySQL ang nagse-save ng user information.

Ganito ang basic flow:

```text
User
  |
  v
HTML Form
  |
  v
PHP Backend
  |
  v
MySQL Database
  |
  v
Stored User Data
```

## Connecting PHP to MySQL Using PDO

Ang **PDO (PHP Data Objects)** ay isang PHP interface na ginagamit para makakonekta sa databases at makapag-execute ng SQL queries.

### Example

```php
<?php

$host = "localhost";
$dbname = "company_db";
$username = "root";
$password = "";

try {

    $pdo = new PDO(
        "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
        $username,
        $password
    );

    $pdo->setAttribute(
        PDO::ATTR_ERRMODE,
        PDO::ERRMODE_EXCEPTION
    );

    echo "Database connected successfully!";

} catch (PDOException $e) {

    echo "Connection failed.";

}
```

### Explanation

- `$host` – Address ng MySQL server.
- `$dbname` – Pangalan ng database.
- `$username` – Database username.
- `$password` – Database password.
- `new PDO()` – Gumagawa ng database connection.
- `try` – Dito sinusubukan ang connection.
- `catch` – Dito hinahandle ang connection error.

## Inserting Data Using PHP

Assume na mayroon tayong `users` table:

| id | name | email |
|---|---|---|
| 1 | Juan | juan@example.com |

PHP example:

```php
<?php

$name = "Pedro";
$email = "pedro@example.com";

$sql = "INSERT INTO users (name, email)
        VALUES (:name, :email)";

$stmt = $pdo->prepare($sql);

$stmt->execute([
    "name" => $name,
    "email" => $email
]);

echo "User inserted successfully!";
```

### Bakit gumagamit tayo ng prepare()?

Ang `prepare()` ay ginagamit para maghanda ng SQL statement na may placeholders.

Pagkatapos, ang `execute()` ang nagpapasa ng actual values.

Nakakatulong ito para maiwasan ang SQL injection.

## Retrieving Data Using PHP

```php
<?php

$sql = "SELECT * FROM users";

$stmt = $pdo->query($sql);

$users = $stmt->fetchAll(PDO::FETCH_ASSOC);

foreach ($users as $user) {

    echo $user["name"] . "<br>";
    echo $user["email"] . "<br>";

}
```

### Explanation

- `query()` – Nag-e-execute ng SQL query.
- `fetchAll()` – Kinukuha ang result rows.
- `PDO::FETCH_ASSOC` – Ginagamit ang column names bilang array keys.
- `foreach` – Iniisa-isa ang retrieved records.

## Remember

PHP handles the backend logic, while MySQL stores the data.

Ang PDO ay isa sa common ways para mag-connect ang PHP sa MySQL.

---

# 02 – Connecting Laravel to MySQL

## What is Laravel Database Connection?

Ang Laravel ay PHP framework na may built-in database support.

Puwede nitong gamitin ang MySQL para mag-store at mag-retrieve ng application data.

Instead na gumawa ka ng manual PDO connection sa bawat file, gumagamit ang Laravel ng database configuration.

## Step 1: Open Your Laravel Project

Buksan ang Laravel project mo.

Hanapin ang:

```text
Rahi/
│
├── app/
├── bootstrap/
├── config/
├── database/
├── public/
├── resources/
├── routes/
├── .env
└── artisan
```

## Step 2: Configure the .env File

Hanapin ang `.env` file sa root folder ng project.

Example configuration:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=rahi_db
DB_USERNAME=root
DB_PASSWORD=
```

### Explanation

| Variable | Purpose |
|---|---|
| DB_CONNECTION | Database driver |
| DB_HOST | MySQL server address |
| DB_PORT | MySQL port |
| DB_DATABASE | Database name |
| DB_USERNAME | Database username |
| DB_PASSWORD | Database password |

**Important:** Palitan ang values ayon sa actual MySQL configuration mo.

## Step 3: Check config/database.php

Ang `config/database.php` ang naglalaman ng database configuration options ng Laravel.

May MySQL connection settings dito na gumagamit ng environment variables mula sa `.env`.

Normally, hindi mo kailangang baguhin ang configuration na ito kung tama na ang default setup.

## Step 4: Create the Database

Sa MySQL:

```sql
CREATE DATABASE rahi_db;
```

Siguraduhing existing ang database bago kumonekta ang Laravel.

## Step 5: Test the Connection

Sa terminal, pumunta sa Laravel project directory.

Run:

```bash
php artisan migrate
```

Kapag successful ang connection at migrations, makakagawa ang Laravel ng database tables.

Puwede mo ring i-check ang database connection gamit ang Tinker:

```bash
php artisan tinker
```

Then:

```php
DB::connection()->getPdo();
```

Kapag walang connection error, successful ang database connection.

## Common Connection Errors

| Error | Possible Cause |
|---|---|
| Unknown database | Hindi pa nagagawa ang database |
| Access denied | Incorrect username or password |
| Connection refused | MySQL server is not running |
| Connection timed out | Incorrect host, port, or network issue |

## Important: Clear Configuration Cache

Kung nagbago ka ng `.env` values pero hindi pa rin gumagana:

```bash
php artisan config:clear
```

Kapag cached ang configuration, maaaring hindi agad mabasa ang latest `.env` values.

## Remember

Sa Laravel, ang `.env` file ang commonly ginagamit para sa environment-specific database credentials.

Huwag i-upload ang real database passwords sa public GitHub repository.

---

# 03 – Laravel Migrations

## What are Laravel Migrations?

Ang **Migrations** ay ginagamit para i-manage ang structure ng database gamit ang PHP code.

Parang version control sila para sa database schema.

Instead na mano-manong gumawa ng tables sa phpMyAdmin, puwede mong gamitin ang Laravel migrations.

### Simple Analogy

Imagine na may Git history ang application code mo.

Bawat change sa code ay puwedeng i-track.

Ganoon din ang migrations, pero database structure ang mino-monitor nito.

## Step 1: Create a Migration

Run:

```bash
php artisan make:migration create_students_table
```

Gagawa ang Laravel ng migration file sa:

```text
database/migrations/
```

## Step 2: Define the Table

Example:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateStudentsTable extends Migration
{
    public function up()
    {
        Schema::create('students', function (Blueprint $table) {

            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->integer('age')->nullable();
            $table->timestamps();

        });
    }

    public function down()
    {
        Schema::dropIfExists('students');
    }
}
```

### Explanation

| Code | Meaning |
|---|---|
| `Schema::create()` | Creates a table |
| `$table->id()` | Creates an auto-incrementing primary key |
| `$table->string()` | Creates a VARCHAR column |
| `$table->integer()` | Creates an integer column |
| `->unique()` | Prevents duplicate values |
| `->nullable()` | Allows NULL values |
| `$table->timestamps()` | Creates `created_at` and `updated_at` |
| `down()` | Defines how to reverse the migration |

## Step 3: Run the Migration

```bash
php artisan migrate
```

Kapag successful, magkakaroon ng `students` table sa database.

## Other Migration Commands

### Check Migration Status

```bash
php artisan migrate:status
```

### Rollback the Last Batch

```bash
php artisan migrate:rollback
```

Ibinabalik nito ang latest migration batch.

### Reset All Migrations

```bash
php artisan migrate:reset
```

Ibinabalik nito ang lahat ng migrations.

### Refresh Migrations

```bash
php artisan migrate:refresh
```

Ibinabalik at pinapatakbo ulit ang migrations.

**Warning:** Ang `refresh` at `reset` ay maaaring mag-drop ng tables at magresulta sa data loss.

## Remember

- Migration = Database structure management.
- `up()` = Apply changes.
- `down()` = Reverse changes.
- `php artisan migrate` = Run migrations.

---

# 04 – Laravel Seeders and Factories

## What are Seeders?

Ang **Seeders** ay ginagamit para maglagay ng initial o sample data sa database.

Halimbawa, gusto mong magkaroon agad ng admin account o sample users kapag sine-set up ang project.

## Creating a Seeder

Run:

```bash
php artisan make:seeder StudentsTableSeeder
```

Gagawa ang Laravel ng file sa:

```text
database/seeds/
```

Sa Laravel 8, ang default seeder location ay `database/seeders/`.

## Example Seeder

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;

class StudentsTableSeeder extends Seeder
{
    public function run()
    {
        DB::table('students')->insert([

            [
                'name' => 'Juan',
                'email' => 'juan@example.com',
                'age' => 20
            ],

            [
                'name' => 'Pedro',
                'email' => 'pedro@example.com',
                'age' => 22
            ]

        ]);
    }
}
```

## Running a Seeder

```bash
php artisan db:seed --class=StudentsTableSeeder
```

Para patakbuhin ang main seeder:

```bash
php artisan db:seed
```

## What are Factories?

Ang **Factories** ay ginagamit para gumawa ng sample o fake data automatically.

Useful ito kapag kailangan mo ng maraming records para sa testing.

### Create a Factory

```bash
php artisan make:factory StudentFactory --model=Student
```

### Example Factory

```php
<?php

namespace Database\Factories;

use App\Models\Student;
use Illuminate\Database\Eloquent\Factories\Factory;

class StudentFactory extends Factory
{
    protected $model = Student::class;

    public function definition()
    {
        return [
            'name' => $this->faker->name(),
            'email' => $this->faker->unique()->safeEmail(),
            'age' => $this->faker->numberBetween(18, 30),
        ];
    }
}
```

### Explanation

- `faker->name()` – Generates a random name.
- `faker->unique()->safeEmail()` – Generates a unique example email.
- `numberBetween()` – Generates a random number within the given range.

## Using a Factory

Sa Laravel 8:

```php
Student::factory()->count(10)->create();
```

Gagawa ito ng 10 student records sa database.

## Seeder vs Factory

| Seeder | Factory |
|---|---|
| Inserts database seed data | Generates sample data |
| Useful for initial records | Useful for testing |
| Can contain predefined values | Commonly uses Faker |
| Can call factories | Can be called by seeders |

## Remember

- Seeder = Naglalagay ng data.
- Factory = Gumagawa ng sample data.
- Puwede silang gamitin together.

---

# 05 – Laravel Query Builder

## What is Query Builder?

Ang **Laravel Query Builder** ay ginagamit para gumawa at mag-execute ng SQL queries gamit ang Laravel's PHP methods.

Instead na direktang magsulat ng SQL statements, puwede kang gumamit ng methods tulad ng:

- `table()`
- `select()`
- `where()`
- `get()`
- `first()`
- `insert()`
- `update()`
- `delete()`

## Example: Retrieving Data

```php
use Illuminate\Support\Facades\DB;

$students = DB::table('students')->get();
```

Equivalent SQL:

```sql
SELECT * FROM students;
```

## Selecting Specific Columns

```php
$students = DB::table('students')
    ->select('name', 'email')
    ->get();
```

Equivalent SQL:

```sql
SELECT name, email
FROM students;
```

## Using WHERE

```php
$students = DB::table('students')
    ->where('age', '>=', 18)
    ->get();
```

Equivalent SQL:

```sql
SELECT *
FROM students
WHERE age >= 18;
```

## Using ORDER BY

```php
$students = DB::table('students')
    ->orderBy('name', 'asc')
    ->get();
```

Equivalent SQL:

```sql
SELECT *
FROM students
ORDER BY name ASC;
```

## Inserting Data

```php
DB::table('students')->insert([
    'name' => 'Maria',
    'email' => 'maria@example.com',
    'age' => 21
]);
```

Equivalent SQL:

```sql
INSERT INTO students (name, email, age)
VALUES ('Maria', 'maria@example.com', 21);
```

## Updating Data

```php
DB::table('students')
    ->where('id', 1)
    ->update([
        'age' => 25
    ]);
```

Equivalent SQL:

```sql
UPDATE students
SET age = 25
WHERE id = 1;
```

## Deleting Data

```php
DB::table('students')
    ->where('id', 1)
    ->delete();
```

Equivalent SQL:

```sql
DELETE FROM students
WHERE id = 1;
```

## Query Builder Methods

| Method | Purpose |
|---|---|
| `get()` | Retrieves multiple records |
| `first()` | Retrieves the first matching record |
| `find()` | Retrieves a record by primary key in supported query builder usage |
| `where()` | Adds a filtering condition |
| `orderBy()` | Sorts records |
| `insert()` | Inserts records |
| `update()` | Updates records |
| `delete()` | Deletes records |
| `count()` | Counts records |

## Remember

Query Builder = SQL queries written using Laravel's PHP methods.

---

# 06 – Eloquent Relationships

## What is Eloquent?

Ang **Eloquent ORM** ay Laravel's Object-Relational Mapper.

Ginagamit ito para makipag-interact sa database tables gamit ang PHP Models.

Instead na puro SQL queries ang isulat mo, puwede mong gamitin ang models at relationships.

### Example

May dalawang tables tayo:

**users**

| id | name |
|---:|---|
| 1 | Juan |
| 2 | Pedro |

**posts**

| id | user_id | title |
|---:|---:|---|
| 1 | 1 | My First Post |
| 2 | 1 | SQL Basics |
| 3 | 2 | Laravel Guide |

Ang `user_id` ang foreign key na tumutukoy sa user na gumawa ng post.

## 1. One-to-One Relationship

Ang One-to-One ay relationship kung saan ang isang record ay may isang related record.

Example:

- One User has one Profile.
- One Profile belongs to one User.

### User Model

```php
public function profile()
{
    return $this->hasOne(Profile::class);
}
```

### Profile Model

```php
public function user()
{
    return $this->belongsTo(User::class);
}
```

## 2. One-to-Many Relationship

Ang One-to-Many ay relationship kung saan ang isang record ay maaaring magkaroon ng maraming related records.

Example:

- One User has many Posts.
- One Post belongs to one User.

### User Model

```php
public function posts()
{
    return $this->hasMany(Post::class);
}
```

### Post Model

```php
public function user()
{
    return $this->belongsTo(User::class);
}
```

## 3. Many-to-Many Relationship

Ang Many-to-Many ay relationship kung saan maraming records sa isang table ang puwedeng magkaroon ng maraming related records sa another table.

Example:

- Many Students can enroll in many Courses.
- Many Courses can have many Students.

Kailangan ng pivot table, halimbawa `course_student`.

### Student Model

```php
public function courses()
{
    return $this->belongsToMany(Course::class);
}
```

### Course Model

```php
public function students()
{
    return $this->belongsToMany(Student::class);
}
```

## Accessing Relationships

Example:

```php
$user = User::find(1);

$posts = $user->posts;
```

Makukuha nito ang posts na associated sa user.

## Eager Loading

```php
$users = User::with('posts')->get();
```

Ginagamit ang eager loading para maiwasan ang unnecessary repeated queries, tulad ng N+1 Query Problem.

## Relationship Summary

| Relationship | Laravel Method |
|---|---|
| One-to-One | `hasOne()` |
| Inverse One-to-One | `belongsTo()` |
| One-to-Many | `hasMany()` |
| Inverse One-to-Many | `belongsTo()` |
| Many-to-Many | `belongsToMany()` |

## Remember

Eloquent Relationships = Pag-connect ng Laravel Models based on database relationships.

---

# 07 – Raw SQL Queries in Laravel

## What are Raw SQL Queries?

Ang **Raw SQL Queries** ay direct SQL statements na ine-execute gamit ang Laravel database tools.

Useful ito kapag kailangan mo ng SQL operation na mas convenient isulat directly kaysa gumamit ng Query Builder.

## Using DB::select()

Ginagamit ang `DB::select()` para mag-retrieve ng records.

```php
use Illuminate\Support\Facades\DB;

$students = DB::select(
    'SELECT * FROM students'
);
```

Equivalent SQL:

```sql
SELECT * FROM students;
```

## Using DB::insert()

```php
DB::insert(
    'INSERT INTO students (name, email, age)
     VALUES (?, ?, ?)',
    ['Juan', 'juan@example.com', 20]
);
```

Ang `?` ay placeholders para sa values.

## Using DB::update()

```php
DB::update(
    'UPDATE students
     SET age = ?
     WHERE id = ?',
    [25, 1]
);
```

## Using DB::delete()

```php
DB::delete(
    'DELETE FROM students
     WHERE id = ?',
    [1]
);
```

## Using Named Bindings

Puwede ring gumamit ng named placeholders.

```php
$students = DB::select(
    'SELECT * FROM students WHERE age > :age',
    ['age' => 18]
);
```

## Why Use Bindings?

Mas safe ang parameter binding kaysa direktang pagsasama ng user input sa SQL string.

Unsafe example:

```php
$sql = "SELECT * FROM users WHERE email = '$email'";
```

Safe approach:

```php
$user = DB::select(
    'SELECT * FROM users WHERE email = ?',
    [$email]
);
```

## Remember

- `DB::select()` = Retrieve data.
- `DB::insert()` = Insert data.
- `DB::update()` = Update data.
- `DB::delete()` = Delete data.
- Always use parameter bindings for user-provided values.

---

# 08 – Database Transactions in Laravel

## What are Database Transactions in Laravel?

Ang Database Transactions sa Laravel ay ginagamit para pagsamahin ang multiple database operations bilang isang transaction.

Kung successful ang lahat, ise-save ang changes.

Kung may error, puwedeng i-rollback ang transaction.

### Simple Analogy

Imagine na nag-transfer ka ng pera.

1. Bawasan ang balance ng sender.
2. Dagdagan ang balance ng receiver.

Kailangang parehong successful ang operations.

## Using DB::transaction()

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function () {

    DB::table('accounts')
        ->where('id', 1)
        ->decrement('balance', 1000);

    DB::table('accounts')
        ->where('id', 2)
        ->increment('balance', 1000);

});
```

### Explanation

- `DB::transaction()` – Nagsisimula at namamahala ng transaction.
- `decrement()` – Binabawasan ang balance.
- `increment()` – Dinadagdagan ang balance.

Kapag successful ang closure, automatic na mag-COMMIT.

Kapag nag-throw ng exception, automatic na mag-ROLLBACK at muling ibabato ang exception.

**Important:** Dapat may tamang validation, tulad ng pag-check kung sapat ang sender balance bago mag-transfer.

## Manual Transaction Control

Puwede ring manual na kontrolin ang transaction.

```php
DB::beginTransaction();

try {

    DB::table('accounts')
        ->where('id', 1)
        ->decrement('balance', 1000);

    DB::table('accounts')
        ->where('id', 2)
        ->increment('balance', 1000);

    DB::commit();

} catch (\Throwable $e) {

    DB::rollBack();

    throw $e;

}
```

## Transaction Methods

| Method | Purpose |
|---|---|
| `DB::beginTransaction()` | Starts a transaction |
| `DB::commit()` | Saves changes |
| `DB::rollBack()` | Cancels uncommitted changes |
| `DB::transaction()` | Automatically manages transaction |

## Remember

Ang transaction ay useful kapag maraming related database operations na kailangang magtagumpay bilang isang unit.

---

# 09 – SQL Security and SQL Injection

## What is SQL Security?

Ang **SQL Security** ay tungkol sa pagprotekta sa database laban sa unauthorized access, malicious queries, at data manipulation.

Isa sa pinaka-importanteng security risks ay ang **SQL Injection**.

## What is SQL Injection?

Ang SQL Injection ay security vulnerability na nangyayari kapag ang malicious input ay naisasama sa SQL query at nababago ang intended behavior nito.

### Simple Analogy

Imagine na may login form.

Ang normal na user ay naglalagay ng email at password.

Pero may attacker na naglalagay ng specially crafted input para baguhin ang SQL query.

Kung unsafe ang application, puwedeng ma-access ang data nang walang proper authorization.

## Unsafe PHP Example

```php
$email = $_POST['email'];

$sql = "SELECT * FROM users
        WHERE email = '$email'";
```

Problem:

Direktang isinasama ang user input sa SQL statement.

Puwedeng mabago ng malicious input ang structure ng query.

## Safe PHP Example Using PDO

```php
$email = $_POST['email'];

$sql = "SELECT * FROM users
        WHERE email = :email";

$stmt = $pdo->prepare($sql);

$stmt->execute([
    'email' => $email
]);

$user = $stmt->fetch(PDO::FETCH_ASSOC);
```

Ang prepared statement at parameter binding ang naghihiwalay sa SQL structure at user-provided values.

## Safe Laravel Query Builder

```php
$user = DB::table('users')
    ->where('email', $email)
    ->first();
```

Ang Laravel Query Builder ay gumagamit ng parameter binding para sa values.

## Safe Laravel Raw Query

```php
$user = DB::select(
    'SELECT * FROM users WHERE email = ?',
    [$email]
);
```

Huwag direktang i-concatenate ang user input sa raw SQL.

## Other Important SQL Security Practices

### 1. Validate User Input

Siguraduhing valid ang data bago ito i-process.

Example:

```php
$request->validate([
    'email' => 'required|email',
    'password' => 'required|min:8'
]);
```

### 2. Use Password Hashing

Huwag mag-store ng plain-text passwords.

Sa Laravel:

```php
use Illuminate\Support\Facades\Hash;

$hashedPassword = Hash::make($request->password);
```

### 3. Use Least Privilege

Bigyan lamang ng necessary database permissions ang application account.

Halimbawa, hindi dapat magkaroon ng unnecessary administrative privileges ang ordinaryong application connection.

### 4. Protect Database Credentials

- Huwag i-commit ang `.env` file.
- Gumamit ng secure environment variables.
- Huwag i-display ang database passwords sa error messages.
- Gumamit ng secure production configuration.

### 5. Avoid Trusting User Input

Kahit galing sa form, API, o frontend application ang data, kailangan pa rin itong i-validate at i-handle safely.

## Important: Dynamic Column Names

Hindi lahat ng SQL parts ay puwedeng i-bind bilang values.

Halimbawa, ang column name sa `ORDER BY` ay hindi ordinaryong bindable value.

Gumamit ng whitelist:

```php
$allowedColumns = [
    'name',
    'email',
    'created_at'
];

$sortBy = $request->input('sort_by');

if (!in_array($sortBy, $allowedColumns, true)) {
    $sortBy = 'name';
}

$users = DB::table('users')
    ->orderBy($sortBy)
    ->get();
```

## Remember

SQL Injection Prevention = Prepared Statements + Parameter Binding + Input Validation + Proper Access Control.

---

# 10 – Database Backup and Restore

## What is Database Backup?

Ang **Database Backup** ay paggawa ng copy ng database para may recovery option kapag nagkaroon ng:

- Accidental deletion.
- Database corruption.
- Server failure.
- Failed deployment.
- Data loss.

### Simple Analogy

Imagine na may important document ka.

Gumagawa ka ng backup copy para kapag nawala o nasira ang original, may copy ka pa.

Ganoon din ang database backup.

## MySQL Backup Using mysqldump

Ang `mysqldump` ay command-line utility na ginagamit para mag-export ng MySQL database.

### Backup a Database

```bash
mysqldump -u root -p rahi_db > rahi_backup.sql
```

### Explanation

- `mysqldump` – MySQL backup utility.
- `-u root` – Database username.
- `-p` – Hihingi ng password.
- `rahi_db` – Database name.
- `>` – Redirects output into a file.
- `rahi_backup.sql` – Backup file.

Kapag successful, magkakaroon ka ng SQL backup file.

## Restoring a Database

Para ibalik ang backup:

```bash
mysql -u root -p rahi_db < rahi_backup.sql
```

### Explanation

- `mysql` – MySQL command-line client.
- `-u root` – Database username.
- `-p` – Hihingi ng password.
- `rahi_db` – Target database.
- `<` – Reads SQL commands from the backup file.

Siguraduhing existing ang target database bago mag-restore.

## Backup with Database Creation Statements

Puwede ring gumamit ng:

```bash
mysqldump -u root -p --databases rahi_db > rahi_backup.sql
```

Ang `--databases` option ay nagsasama ng database creation statement sa dump.

## Backup Only Specific Tables

```bash
mysqldump -u root -p rahi_db students users > selected_tables.sql
```

Mag-e-export ito ng selected tables lamang.

## Backup in Laravel Projects

Ang Laravel ay hindi mismo ang database backup utility.

Karaniwang ginagamit ang MySQL tools o dedicated backup packages.

Puwede mong i-backup ang database ng Laravel application gamit ang `mysqldump` kahit Laravel ang backend framework mo.

## Important Backup Practices

1. Mag-backup regularly.
2. Mag-store ng backup sa secure location.
3. Huwag mag-store ng database backups sa public folder.
4. Limitahan ang access sa backup files.
5. Gumawa ng restore tests para siguraduhing valid ang backup.
6. Panatilihin ang backup retention policy.
7. Consider off-site or cloud backups para may protection kapag nasira ang main server.

## Remember

- Backup = Gumawa ng copy ng database.
- Restore = Ibalik ang database mula sa backup.
- `mysqldump` = Common MySQL backup utility.

---

# Final Summary – Phase 10

| Lesson | Important Concept |
|---|---|
| 01 – MySQL with PHP | Connecting PHP applications to MySQL |
| 02 – Connecting Laravel to MySQL | Database configuration using `.env` |
| 03 – Laravel Migrations | Managing database structure using code |
| 04 – Laravel Seeders and Factories | Inserting and generating sample data |
| 05 – Laravel Query Builder | Writing SQL queries using Laravel methods |
| 06 – Eloquent Relationships | Connecting database tables using Models |
| 07 – Raw SQL Queries in Laravel | Executing direct SQL statements |
| 08 – Database Transactions in Laravel | Managing multiple database operations safely |
| 09 – SQL Security and SQL Injection | Protecting databases against malicious queries |
| 10 – Database Backup and Restore | Creating and restoring database copies |

## Important Laravel Commands to Remember

```bash
# Run migrations
php artisan migrate

# Check migration status
php artisan migrate:status

# Rollback migrations
php artisan migrate:rollback

# Create migration
php artisan make:migration create_students_table

# Create seeder
php artisan make:seeder StudentsTableSeeder

# Run seeders
php artisan db:seed

# Create factory
php artisan make:factory StudentFactory --model=Student

# Open Laravel Tinker
php artisan tinker

# Clear configuration cache
php artisan config:clear
```

## Important Database Commands to Remember

```sql
-- Create database
CREATE DATABASE rahi_db;

-- Create table
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE
);

-- Insert data
INSERT INTO students (name, email)
VALUES ('Juan', 'juan@example.com');

-- Retrieve data
SELECT * FROM students;

-- Update data
UPDATE students
SET name = 'Pedro'
WHERE id = 1;

-- Delete data
DELETE FROM students
WHERE id = 1;
```

## Important Notes

1. Ang Laravel examples sa reviewer na ito ay compatible sa Laravel 8 conventions.
2. Ang `.env` file ay para sa environment-specific configuration. Huwag itong i-commit sa public GitHub repository.
3. Gumamit ng parameter binding para maiwasan ang SQL injection.
4. Mag-ingat sa migration rollback at refresh commands dahil puwedeng maapektuhan ang existing data.
5. Mag-backup muna bago magsagawa ng risky database operations.
6. Subukan muna ang database changes sa local o staging environment bago i-deploy sa production.

---

**End of Phase 10 – SQL Integration with PHP and Laravel**