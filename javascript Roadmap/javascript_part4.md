# Phase 04 – JavaScript Loops

Ang Loops ay ginagamit para paulit-ulit na mag-execute ng block of code habang natutupad ang isang condition o habang may elements pang kailangang i-process.

Common uses ng loops:
- Pag-display ng numbers.
- Pag-compute ng total.
- Pag-process ng arrays.
- Pag-display ng records mula sa database.
- Pag-ulit ng isang task hanggang matugunan ang isang condition.

## Table of Contents

1. [Lesson 21 – For Loop](#lesson-21--for-loop)
2. [Lesson 22 – While Loop](#lesson-22--while-loop)
3. [Lesson 23 – Do While Loop](#lesson-23--do-while-loop)
4. [Lesson 24 – Break and Continue](#lesson-24--break-and-continue)
5. [Lesson 25 – For In and For Of](#lesson-25--for-in-and-for-of)

---

## Lesson 21 – For Loop

### Purpose

Ang `for` loop ay ginagamit para ulitin ang isang block of code nang ilang beses.

Useful ito kapag alam mo kung ilang beses mo gustong ulitin ang isang operation, tulad ng pag-display ng numbers from 1 to 10.

### Syntax

```javascript
for (initialization; condition; update) {
    // Code to repeat
}
```

May tatlong important parts ang `for` loop:

| Part | Purpose |
|---|---|
| Initialization | Nagse-set ng starting value |
| Condition | Chine-check kung dapat pang magpatuloy ang loop |
| Update | Nagbabago ng value pagkatapos ng bawat iteration |

### Sample Code

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

Output:

```text
1
2
3
4
5
```

### How It Works

1. `let i = 1` – nagsisimula ang counter sa 1.
2. `i <= 5` – chine-check kung ang value ng `i` ay 5 or below.
3. `console.log(i)` – ipinapakita ang current value.
4. `i++` – dinadagdagan ng 1 ang counter.
5. Uulitin ang process hanggang maging false ang condition.

Kapag ang `i` ay naging 6, false na ang `i <= 5`, kaya matatapos ang loop.

### Practical Example: Getting the Total

```javascript
let total = 0;

for (let i = 1; i <= 5; i++) {
    total += i;
}

console.log(total); // 15
```

### How It Works

Sa bawat iteration, idinadagdag ang current value ng `i` sa `total`.

| Iteration | Current `i` | Total |
|---|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 3 | 6 |
| 4 | 4 | 10 |
| 5 | 5 | 15 |

Ginamit natin ang `total += i` para idagdag ang bawat number sa existing total.

### Example: Display Even Numbers

```javascript
for (let i = 2; i <= 20; i += 2) {
    console.log(i);
}
```

Ang `i += 2` ay nagdadagdag ng 2 sa bawat iteration, kaya even numbers lang ang maipapakita.

---

## Lesson 22 – While Loop

### Purpose

Ang `while` loop ay ginagamit para ulitin ang code habang true ang isang condition.

Unlike sa `for` loop, hindi nakalagay sa syntax nito ang initialization at update. Ikaw mismo ang magse-set at mag-u-update ng variable sa loob ng code.

### Syntax

```javascript
while (condition) {
    // Code to repeat
}
```

### Sample Code

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}
```

Output:

```text
1
2
3
4
5
```

### How It Works

1. Nagsimula ang `i` sa 1.
2. Chine-check kung `i <= 5`.
3. Kapag true, ie-execute ang code sa loob ng loop.
4. Dinadagdagan ng 1 ang `i` gamit ang `i++`.
5. Babalik ulit sa condition.
6. Kapag false na ang condition, matatapos ang loop.

### Practical Example: Sum of Numbers

```javascript
let i = 1;
let total = 0;

while (i <= 10) {
    total += i;
    i++;
}

console.log(total); // 55
```

Kinukuha nito ang sum ng numbers from 1 to 10.

### Important: Avoid Infinite Loops

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);
}
```

May problema ang code na ito dahil hindi nagbabago ang value ng `i`.

Laging true ang `i <= 5`, kaya hindi matatapos ang loop. Tinatawag itong infinite loop.

**Best Practice:** Siguraduhing may update o paraan para maging false ang condition ng loop.

---

## Lesson 23 – Do While Loop

### Purpose

Ang `do...while` loop ay ginagamit para ulitin ang code habang true ang condition, pero may importanteng difference ito sa ordinary `while` loop.

Sa `do...while`, ie-execute muna ang code bago i-check ang condition.

Ibig sabihin, guaranteed na tatakbo ang code sa loob nito at least once.

### Syntax

```javascript
do {
    // Code to execute
} while (condition);
```

### Sample Code

```javascript
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 5);
```

Output:

```text
1
2
3
4
5
```

### How It Works

1. Ie-execute muna ang code sa loob ng `do`.
2. Ipapakita ang current value ng `i`.
3. Dadagdagan ng 1 ang `i`.
4. Pagkatapos, iche-check ang condition sa `while`.
5. Kapag true, uulitin ang process.
6. Kapag false, matatapos ang loop.

### Difference Between While and Do While

```javascript
let a = 10;

while (a < 5) {
    console.log("While Loop");
}
```

Walang output dahil false agad ang condition.

Compare naman dito:

```javascript
let b = 10;

do {
    console.log("Do While Loop");
} while (b < 5);
```

Output:

```text
Do While Loop
```

Kahit false ang condition, na-execute pa rin ang code once dahil nauuna ang `do` bago ang condition check.

### Practical Use

Useful ang `do...while` kapag gusto mong siguraduhing may unang execution bago mag-check ng condition, halimbawa sa isang menu system na kailangang ma-display muna bago magtanong kung uulit pa ang user.

---

## Lesson 24 – Break and Continue

### Purpose

Ang `break` at `continue` ay ginagamit para kontrolin ang behavior ng loops.

- `break` – tuluyang ihihinto ang loop.
- `continue` – lalaktawan ang current iteration at magpapatuloy sa next iteration.

### Break Statement

```javascript
for (let i = 1; i <= 10; i++) {
    if (i === 5) {
        break;
    }

    console.log(i);
}
```

Output:

```text
1
2
3
4
```

### How It Works

1. Magsisimula ang loop sa 1.
2. Ipapakita ang numbers hanggang 4.
3. Kapag naging 5 ang `i`, magiging true ang `i === 5`.
4. Ie-execute ang `break`.
5. Tuluyang matatapos ang loop.

Hindi na ipapakita ang 5 dahil nasa unahan ng `console.log()` ang `break`.

### Continue Statement

```javascript
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        continue;
    }

    console.log(i);
}
```

Output:

```text
1
2
4
5
```

### How It Works

Kapag naging 3 ang `i`, ie-execute ang `continue`.

Lalaktawan nito ang remaining code sa current iteration, kaya hindi maaabot ang `console.log(i)` para sa number 3.

Pero hindi nito ihihinto ang buong loop. Magpapatuloy pa rin ito sa next iteration.

### Practical Example: Skip Even Numbers

```javascript
for (let i = 1; i <= 10; i++) {
    if (i % 2 === 0) {
        continue;
    }

    console.log(i);
}
```

Output:

```text
1
3
5
7
9
```

Ang `i % 2 === 0` ay nagche-check kung even ang number. Kapag even, lalaktawan ito.

### Difference Between Break and Continue

| Keyword | Behavior |
|---|---|
| `break` | Stops the entire loop |
| `continue` | Skips the current iteration |

---

## Lesson 25 – For In and For Of

### Purpose

Ang `for...in` at `for...of` ay ginagamit para mag-iterate o mag-loop through collections of data.

Pero magkaiba ang kanilang ginagamit na values.

- `for...in` – ginagamit para i-iterate ang enumerable property keys ng isang object.
- `for...of` – ginagamit para i-iterate ang values ng iterable objects tulad ng arrays at strings.

### For In Loop

Ang `for...in` ay commonly ginagamit para i-access ang property names o keys ng isang object.

#### Sample Code

```javascript
let student = {
    name: "Karl",
    age: 21,
    course: "BSIT"
};

for (let key in student) {
    console.log(key);
}
```

Output:

```text
name
age
course
```

### How It Works

1. Gumawa tayo ng object na `student`.
2. Ang `key` ay temporary variable na naglalaman ng current property name.
3. Sa bawat iteration, kinukuha ng loop ang next property key.
4. Ipinapakita ng `console.log(key)` ang property name.

#### Accessing Object Values

Puwede mong gamitin ang key para makuha ang corresponding value.

```javascript
let student = {
    name: "Karl",
    age: 21,
    course: "BSIT"
};

for (let key in student) {
    console.log(key + ": " + student[key]);
}
```

Output:

```text
name: Karl
age: 21
course: BSIT
```

Ang `student[key]` ay ginagamit para makuha ang value gamit ang property key.

### For Of Loop

Ang `for...of` ay ginagamit para makuha ang actual values ng isang iterable object, tulad ng array o string.

#### Sample Code: Array

```javascript
let fruits = ["Apple", "Banana", "Mango"];

for (let fruit of fruits) {
    console.log(fruit);
}
```

Output:

```text
Apple
Banana
Mango
```

### How It Works

1. Gumawa tayo ng array na `fruits`.
2. Ang `fruit` ay temporary variable na tumatanggap ng current array element.
3. Sa bawat iteration, kinukuha nito ang next value.
4. Ipinapakita ang current fruit sa console.

#### Sample Code: String

```javascript
let name = "Karl";

for (let letter of name) {
    console.log(letter);
}
```

Output:

```text
K
a
r
l
```

Dahil iterable ang string, puwede ring gamitin ang `for...of` para i-iterate ang bawat character.

### Difference Between For In and For Of

| Feature | For In | For Of |
|---|---|---|
| Returns | Property keys | Values |
| Common use | Objects | Arrays and strings |
| Example result | `"name"` | `"Karl"` |
| Best for | Object properties | Iterable values |

**Important:** Huwag basta gamitin ang `for...in` para sa arrays kung values ang kailangan mo. Maaari nitong ibigay ang array indexes bilang strings, hindi ang actual elements.

---

## Phase 04 Summary

Sa phase na ito, natutunan natin kung paano ulitin ang code at kontrolin kung kailan ito magpapatuloy o matatapos.

| Lesson | Topic | Main Purpose |
|---|---|---|
| 21 | For Loop | Repeat code gamit ang initialization, condition, at update |
| 22 | While Loop | Repeat code habang true ang condition |
| 23 | Do While Loop | Execute muna bago i-check ang condition |
| 24 | Break and Continue | Stop o skip ng loop iteration |
| 25 | For In and For Of | Iterate through object properties at iterable values |

### Key Takeaways

- Use `for` kapag may clear starting point at update.
- Use `while` kapag condition ang pangunahing basehan ng repetition.
- Use `do...while` kapag kailangan ng at least one execution.
- Use `break` para ihinto ang buong loop.
- Use `continue` para laktawan ang current iteration.
- Use `for...in` para sa object property keys.
- Use `for...of` para sa iterable values tulad ng arrays at strings.

**End of Phase 04 – JavaScript Loops**