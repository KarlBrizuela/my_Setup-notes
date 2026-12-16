# Phase 5 – HTML Tables


---

## Table of Contents

- [Lesson 21 – Table Structure](#lesson-21--table-structure)
- [Lesson 22 – Table Rows, Headers and Data](#lesson-22--table-rows-headers-and-data)
- [Lesson 23 – Colspan and Rowspan](#lesson-23--colspan-and-rowspan)
- [Lesson 24 – Table Head, Body and Footer](#lesson-24--table-head-body-and-footer)
- [Lesson 25 – Building a Real-World Data Table](#lesson-25--building-a-real-world-data-table)

---

# Lesson 21 – Table Structure

## 1. What is an HTML Table?

Ang HTML table ay ginagamit para mag-display ng data sa isang organized na format gamit ang rows and columns.

Halimbawa, kung gusto mong ipakita ang listahan ng students at kanilang information, mas madaling basahin kung naka-table format.

Ang HTML table ay binubuo ng iba't ibang elements na nagtutulungan para mabuo ang structure nito.

## 2. The `<table>` Element

Ang `<table>` element ang main container ng isang HTML table.

Lahat ng table rows, headers, at data cells ay inilalagay sa loob nito.

### Example:

```html
<table>
    <tr>
        <td>John</td>
        <td>20</td>
    </tr>
    <tr>
        <td>Maria</td>
        <td>22</td>
    </tr>
</table>
```

Sa example na ito:
- `<table>` – Main container ng table.
- `<tr>` – Gumagawa ng table row.
- `<td>` – Gumagawa ng table data cell.

## 3. Understanding Rows and Columns

May dalawang importanteng concepts sa HTML tables:

**Rows**

Ang rows ay horizontal na arrangement ng data. Gumagamit tayo ng `<tr>` para gumawa ng isang row.

**Columns**

Ang columns naman ay vertical na arrangement ng data. Nabubuo ang columns depende sa dami at alignment ng cells sa bawat row.

Halimbawa:

```html
<table>
    <tr>
        <td>Name</td>
        <td>Age</td>
        <td>City</td>
    </tr>

    <tr>
        <td>John</td>
        <td>20</td>
        <td>Manila</td>
    </tr>
</table>
```

Ang table na ito ay may:
- 2 rows
- 3 columns

## 4. Basic Table Styling

By default, hindi automatic na may visible borders ang HTML table.

Para magkaroon ng proper spacing at borders, mas recommended na gumamit ng CSS.

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Table</title>

    <style>
        table {
            border-collapse: collapse;
            width: 100%;
        }

        td {
            border: 1px solid black;
            padding: 10px;
        }
    </style>
</head>
<body>

    <h1>Student Information</h1>

    <table>
        <tr>
            <td>John</td>
            <td>20</td>
        </tr>

        <tr>
            <td>Maria</td>
            <td>22</td>
        </tr>
    </table>

</body>
</html>
```

### CSS Properties Used

| Property | Purpose |
|---|---|
| `border` | Naglalagay ng border sa cells. |
| `padding` | Nagbibigay ng space sa loob ng cells. |
| `width` | Nagtatakda ng lapad ng table. |
| `border-collapse` | Pinagsasama ang borders ng adjacent cells. |

## 5. Important Reminders

- Ang `<table>` ang main container ng table.
- Ang `<tr>` ay ginagamit para gumawa ng rows.
- Ang `<td>` ay ginagamit para maglagay ng regular data.
- Ang CSS ang ginagamit para i-style ang table.
- Huwag gumamit ng HTML tables para lang i-layout ang buong webpage. Tables are intended for tabular data.

### Key Takeaways

Sa lesson na ito, natutunan natin ang basic structure ng HTML table at kung paano gumagana ang rows and columns.

---

# Lesson 22 – Table Rows, Headers and Data

## 1. Understanding Table Rows

Ang `<tr>` ay nangangahulugang **Table Row**.

Ginagamit ito para gumawa ng horizontal row sa loob ng table.

Example:

```html
<table>
    <tr>
        <td>Apple</td>
        <td>Fruit</td>
    </tr>

    <tr>
        <td>Carrot</td>
        <td>Vegetable</td>
    </tr>
</table>
```

May dalawang rows ang table dahil may dalawang `<tr>` elements.

## 2. Understanding Table Data – `<td>`

Ang `<td>` ay nangangahulugang **Table Data**.

Ginagamit ito para maglagay ng ordinary data sa isang table cell.

Example:

```html
<table>
    <tr>
        <td>Product Name</td>
        <td>Price</td>
    </tr>
</table>
```

Bawat `<td>` ay kumakatawan sa isang cell.

## 3. Understanding Table Headers – `<th>`

Ang `<th>` ay nangangahulugang **Table Header**.

Ginagamit ito para tukuyin ang heading o label ng isang row o column.

Example:

```html
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Address</th>
    </tr>

    <tr>
        <td>John</td>
        <td>20</td>
        <td>Manila</td>
    </tr>
</table>
```

Sa example na ito:
- `Name` – Header para sa pangalan.
- `Age` – Header para sa edad.
- `Address` – Header para sa address.

By default, browsers usually display `<th>` text as bold and centered. Pero puwede itong baguhin gamit ang CSS.

## 4. The `scope` Attribute

Ang `scope` attribute ay ginagamit sa `<th>` para mas malinaw na tukuyin kung anong cells ang nire-represent ng isang header.

May dalawang common values:

**`scope="col"`**

Ginagamit kapag ang header ay para sa isang column.

**`scope="row"`**

Ginagamit kapag ang header ay para sa isang row.

Example:

```html
<table>
    <tr>
        <th scope="col">Product</th>
        <th scope="col">Price</th>
        <th scope="col">Stock</th>
    </tr>

    <tr>
        <th scope="row">Keyboard</th>
        <td>₱800</td>
        <td>15</td>
    </tr>

    <tr>
        <th scope="row">Mouse</th>
        <td>₱450</td>
        <td>30</td>
    </tr>
</table>
```

Sa example:
- Ang column headers ay gumagamit ng `scope="col"`.
- Ang product names ay gumagamit ng `scope="row"` dahil sila ang row headers.

Mahalaga ang `scope` para mas madaling maintindihan ng assistive technologies ang relationship ng headers at data cells.

## 5. Difference Between `<th>` and `<td>`

| Element | Purpose |
|---|---|
| `<th>` | Para sa header o label ng row/column. |
| `<td>` | Para sa ordinary data. |

Example:

```html
<table>
    <tr>
        <th>Name</th>
        <th>Course</th>
    </tr>

    <tr>
        <td>John</td>
        <td>BSIT</td>
    </tr>
</table>
```

Ang `Name` at `Course` ay headers, habang ang `John` at `BSIT` ay actual data.

## 6. Styling Headers and Data

Puwede mong i-style nang magkahiwalay ang `<th>` at `<td>`.

```html
<style>
    table {
        border-collapse: collapse;
        width: 100%;
    }

    th, td {
        border: 1px solid #ccc;
        padding: 12px;
        text-align: left;
    }

    th {
        background-color: #eeeeee;
    }
</style>
```

### Key Takeaways

Sa lesson na ito, natutunan natin ang pagkakaiba ng table rows, headers, at data cells.

Tandaan:
- `<tr>` = Table Row
- `<th>` = Table Header
- `<td>` = Table Data
- `scope="col"` = Column Header
- `scope="row"` = Row Header

---

# Lesson 23 – Colspan and Rowspan

## 1. What are Colspan and Rowspan?

May pagkakataon na kailangan nating pagsamahin ang multiple cells sa isang HTML table.

Dito ginagamit ang:
- `colspan`
- `rowspan`

Ang dalawang ito ay attributes na ginagamit sa `<th>` at `<td>` elements.

## 2. Understanding `colspan`

Ang `colspan` ay ginagamit para pagsamahin ang isang cell across multiple columns.

Halimbawa, kung gusto mong magkaroon ng isang heading na sumasakop sa tatlong columns, maaari mong gamitin ang `colspan="3"`.

Example:

```html
<table border="1">
    <tr>
        <th colspan="3">Student Information</th>
    </tr>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Course</th>
    </tr>

    <tr>
        <td>John</td>
        <td>20</td>
        <td>BSIT</td>
    </tr>
</table>
```

Sa example:
- Ang `Student Information` ay sumasakop sa 3 columns.
- Ginamit ang `colspan="3"` para pagsamahin ang tatlong column spaces.

## 3. Understanding `rowspan`

Ang `rowspan` naman ay ginagamit para pagsamahin ang isang cell across multiple rows.

Example:

```html
<table border="1">
    <tr>
        <th>Name</th>
        <th>Subject</th>
        <th>Grade</th>
    </tr>

    <tr>
        <td rowspan="2">John</td>
        <td>Math</td>
        <td>90</td>
    </tr>

    <tr>
        <td>Science</td>
        <td>95</td>
    </tr>
</table>
```

Sa example:
- Ang `John` ay sumasakop sa dalawang rows.
- Ginamit ang `rowspan="2"` para hindi na ulitin ang pangalan sa second row.

## 4. Combining Colspan and Rowspan

Puwede ring gamitin ang `colspan` at `rowspan` sa iisang table.

Example:

```html
<table border="1">
    <tr>
        <th rowspan="2">Name</th>
        <th colspan="2">Grades</th>
    </tr>

    <tr>
        <th>Math</th>
        <th>Science</th>
    </tr>

    <tr>
        <td>John</td>
        <td>90</td>
        <td>95</td>
    </tr>

    <tr>
        <td>Maria</td>
        <td>92</td>
        <td>96</td>
    </tr>
</table>
```

Explanation:
- Ang `Name` header ay sumasakop sa dalawang rows.
- Ang `Grades` header ay sumasakop sa dalawang columns.
- Ang `Math` at `Science` ay subheaders sa ilalim ng `Grades`.

## 5. Important Rules

Kapag gumagamit ng `colspan` at `rowspan`, mahalagang tama ang pagkakaayos ng cells.

Common mistakes:
- Mali ang bilang ng columns sa `colspan`.
- Hindi isinasaalang-alang ang cells na sakop na ng `rowspan`.
- Nagdadagdag ng unnecessary cells sa rows.
- Nagiging inconsistent ang table structure.

Tandaan na ang `colspan` at `rowspan` ay nakakaapekto sa overall grid structure ng table.

## 6. When Should You Use Them?

| Attribute | Best Used For |
|---|---|
| `colspan` | Grouped headings at combined columns. |
| `rowspan` | Shared labels across multiple rows. |

### Key Takeaways

- `colspan` = Horizontal cell merging.
- `rowspan` = Vertical cell merging.
- Puwedeng gamitin ang dalawa sa isang table.
- Siguraduhing consistent at madaling maintindihan ang table structure.

---

# Lesson 24 – Table Head, Body and Footer

## 1. Understanding Semantic Table Sections

Kapag mas mahaba at mas complex ang isang HTML table, mas magandang hatiin ito sa logical sections.

Ginagamit natin ang:
- `<thead>`
- `<tbody>`
- `<tfoot>`

Ang mga ito ay semantic elements na tumutulong para maging organized at meaningful ang table structure.

## 2. The `<thead>` Element

Ang `<thead>` ay ginagamit para sa header section ng table.

Karaniwang inilalagay dito ang column headings.

Example:

```html
<table>
    <thead>
        <tr>
            <th>Product</th>
            <th>Price</th>
            <th>Quantity</th>
        </tr>
    </thead>
</table>
```

Sa example, ang `Product`, `Price`, at `Quantity` ang headers ng table.

## 3. The `<tbody>` Element

Ang `<tbody>` ay ginagamit para sa main data section ng table.

Dito inilalagay ang actual records o information.

Example:

```html
<table>
    <thead>
        <tr>
            <th>Product</th>
            <th>Price</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Keyboard</td>
            <td>₱800</td>
        </tr>

        <tr>
            <td>Mouse</td>
            <td>₱450</td>
        </tr>
    </tbody>
</table>
```

Ang mga product records ay nasa loob ng `<tbody>`.

## 4. The `<tfoot>` Element

Ang `<tfoot>` ay ginagamit para sa footer section ng table.

Madalas itong gamitin para sa:
- Total values
- Summary information
- Overall calculations
- Additional table notes

Example:

```html
<table>
    <thead>
        <tr>
            <th>Product</th>
            <th>Price</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Keyboard</td>
            <td>₱800</td>
        </tr>

        <tr>
            <td>Mouse</td>
            <td>₱450</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <th scope="row">Total</th>
            <td>₱1,250</td>
        </tr>
    </tfoot>
</table>
```

Sa example, ang footer ay nagpapakita ng total price ng products.

## 5. Complete Table Structure

Narito ang isang complete example na gumagamit ng lahat ng semantic table sections.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Sales Report</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th, td {
            border: 1px solid #ccc;
            padding: 12px;
            text-align: left;
        }

        thead {
            background-color: #eeeeee;
        }

        tfoot {
            background-color: #f5f5f5;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <h1>Monthly Sales Report</h1>

    <table>
        <thead>
            <tr>
                <th scope="col">Product</th>
                <th scope="col">Quantity</th>
                <th scope="col">Total Sales</th>
            </tr>
        </thead>

        <tbody>
            <tr>
                <td>Keyboard</td>
                <td>10</td>
                <td>₱8,000</td>
            </tr>

            <tr>
                <td>Mouse</td>
                <td>15</td>
                <td>₱6,750</td>
            </tr>

            <tr>
                <td>Monitor</td>
                <td>5</td>
                <td>₱25,000</td>
            </tr>
        </tbody>

        <tfoot>
            <tr>
                <th scope="row" colspan="2">Grand Total</th>
                <td>₱39,750</td>
            </tr>
        </tfoot>
    </table>

</body>
</html>
```

## 6. Why Use These Elements?

| Element | Purpose |
|---|---|
| `<thead>` | Header section ng table. |
| `<tbody>` | Main data section. |
| `<tfoot>` | Summary o footer section. |

Benefits:
- Mas organized ang HTML code.
- Mas madaling basahin at i-maintain.
- Mas malinaw ang purpose ng bawat section.
- Mas madaling i-target gamit ang CSS.
- Mas meaningful ang table structure para sa assistive technologies.

### Important Note

Hindi required na gamitin ang `<thead>`, `<tbody>`, at `<tfoot>` sa bawat table.

Pero recommended ang paggamit nito kapag may distinct header, data, at summary sections ang table.

### Key Takeaways

Sa lesson na ito, natutunan natin kung paano hatiin ang HTML table sa semantic sections gamit ang `<thead>`, `<tbody>`, at `<tfoot>`.

---

# Lesson 25 – Building a Real-World Data Table

## 1. Applying Everything We Learned

Sa final lesson ng Phase 5, pagsasamahin natin ang mga concepts mula sa previous lessons.

Gagawa tayo ng isang realistic na **Student Records Table**.

Gagamitin natin ang:
- `<table>`
- `<thead>`
- `<tbody>`
- `<tfoot>`
- `<tr>`
- `<th>`
- `<td>`
- `colspan`
- `rowspan`
- `scope`

Ang goal ay gumawa ng organized, semantic, at readable na data table.

## 2. Project Overview

Ang Student Records Table ay magpapakita ng information tungkol sa students.

Ang columns ay:
- Student ID
- Student Name
- Course
- Year Level
- Status

Magkakaroon din tayo ng summary section sa footer.

## 3. Complete HTML Code

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Student Records</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 30px;
            background-color: #f5f5f5;
        }

        h1 {
            text-align: center;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background-color: white;
        }

        caption {
            font-size: 20px;
            font-weight: bold;
            margin-bottom: 15px;
        }

        th, td {
            border: 1px solid #ccc;
            padding: 12px;
            text-align: left;
        }

        thead {
            background-color: #333;
            color: white;
        }

        tbody tr:nth-child(even) {
            background-color: #f2f2f2;
        }

        tfoot {
            background-color: #ddd;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <h1>Student Records</h1>

    <table>

        <caption>Registered Student Information</caption>

        <thead>
            <tr>
                <th scope="col">Student ID</th>
                <th scope="col">Student Name</th>
                <th scope="col">Course</th>
                <th scope="col">Year Level</th>
                <th scope="col">Status</th>
            </tr>
        </thead>

        <tbody>
            <tr>
                <td>2026-001</td>
                <td>John Santos</td>
                <td>BSIT</td>
                <td>1st Year</td>
                <td>Regular</td>
            </tr>

            <tr>
                <td>2026-002</td>
                <td>Maria Reyes</td>
                <td>BSCS</td>
                <td>2nd Year</td>
                <td>Regular</td>
            </tr>

            <tr>
                <td>2026-003</td>
                <td>Mark Dela Cruz</td>
                <td>BSIT</td>
                <td>3rd Year</td>
                <td>Irregular</td>
            </tr>

            <tr>
                <td>2026-004</td>
                <td>Anna Garcia</td>
                <td>BSHM</td>
                <td>1st Year</td>
                <td>Regular</td>
            </tr>
        </tbody>

        <tfoot>
            <tr>
                <th scope="row" colspan="4">Total Registered Students</th>
                <td>4 Students</td>
            </tr>
        </tfoot>

    </table>

</body>
</html>
```

## 4. Understanding the Project Structure

### A. Document Setup

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Records</title>
</head>
```

Ito ang basic HTML document setup.

- `<!DOCTYPE html>` – Nagde-declare na HTML5 ang document.
- `lang="en"` – Nagse-set ng primary language ng page.
- `<meta charset="UTF-8">` – Nagse-set ng character encoding.
- Viewport meta tag – Tumutulong sa proper display sa iba't ibang screen sizes.
- `<title>` – Title na makikita sa browser tab.

### B. Table Caption

```html
<caption>Registered Student Information</caption>
```

Ang `<caption>` ay nagbibigay ng title o description sa isang table.

Nakakatulong ito para maintindihan agad ng users kung anong information ang ipinapakita.

### C. Table Header

```html
<thead>
    <tr>
        <th scope="col">Student ID</th>
        <th scope="col">Student Name</th>
        <th scope="col">Course</th>
        <th scope="col">Year Level</th>
        <th scope="col">Status</th>
    </tr>
</thead>
```

Dito inilalagay ang column headings.

Ginamit natin ang `scope="col"` para tukuyin na ang bawat header ay para sa corresponding column.

### D. Table Body

```html
<tbody>
    <tr>
        <td>2026-001</td>
        <td>John Santos</td>
        <td>BSIT</td>
        <td>1st Year</td>
        <td>Regular</td>
    </tr>
</tbody>
```

Dito nakalagay ang actual student records.

Bawat `<tr>` ay kumakatawan sa isang student record.

Bawat `<td>` ay naglalaman ng isang specific na information tungkol sa student.

### E. Table Footer

```html
<tfoot>
    <tr>
        <th scope="row" colspan="4">Total Registered Students</th>
        <td>4 Students</td>
    </tr>
</tfoot>
```

Ginamit natin ang `<tfoot>` para mag-display ng summary.

Ang `colspan="4"` ay nangangahulugang ang `Total Registered Students` cell ay sumasakop sa apat na columns.

Ang final cell naman ay nagpapakita ng total number of students.

## 5. Understanding the CSS

### Table Width

```css
table {
    width: 100%;
}
```

Ginagawa nitong 100% ng available container width ang table.

### Border Collapse

```css
border-collapse: collapse;
```

Pinagsasama nito ang borders ng adjacent cells para hindi magmukhang double ang lines.

### Cell Padding

```css
th, td {
    padding: 12px;
}
```

Nagbibigay ito ng spacing sa loob ng bawat cell para mas readable ang content.

### Alternating Row Colors

```css
tbody tr:nth-child(even) {
    background-color: #f2f2f2;
}
```

Ang `:nth-child(even)` ay CSS pseudo-class na nagta-target sa even-numbered rows.

Nakakatulong ito para mas madaling sundan ang information sa table.

### Table Footer Styling

```css
tfoot {
    background-color: #ddd;
    font-weight: bold;
}
```

Binibigyan nito ng visual distinction ang summary section.

## 6. Real-World Best Practices

Kapag gumagawa ng HTML tables para sa actual projects, tandaan ang mga sumusunod:

**1. Use Semantic Elements**

Gumamit ng `<thead>`, `<tbody>`, `<tfoot>`, at `<th>` kapag appropriate para mas meaningful ang structure.

**2. Use Proper Headers**

Huwag gamitin ang `<td>` para sa column headings. Gamitin ang `<th>`.

**3. Add a Caption**

Kung makakatulong sa users, maglagay ng `<caption>` para malinaw ang purpose ng table.

**4. Use Scope Attributes**

Gumamit ng `scope="col"` at `scope="row"` para malinaw ang relationship ng headers at data.

**5. Keep Data Organized**

Siguraduhing consistent ang number at order ng cells sa bawat row.

**6. Use CSS for Styling**

Iwasan ang paggamit ng presentational HTML attributes para sa styling. Mas recommended ang CSS.

**7. Consider Small Screens**

Kapag maraming columns ang table, maaaring maging mahirap itong tingnan sa mobile devices.

Puwede mong lagyan ng horizontal scrolling container:

```html
<div class="table-container">
    <table>
        <!-- Table content -->
    </table>
</div>
```

```css
.table-container {
    overflow-x: auto;
}
```

Sa ganitong paraan, puwedeng mag-scroll horizontally ang user kapag mas malapad ang table kaysa sa available screen.

**8. Use Tables Only for Tabular Data**

Huwag gamitin ang tables para sa general webpage layout. Para sa page layout, gamitin ang CSS Flexbox o Grid.

## 7. Common Mistakes to Avoid

| Mistake | Better Practice |
|---|---|
| Using `<td>` for all cells | Use `<th>` for headers. |
| Missing table sections | Organize complex tables using semantic sections. |
| Incorrect `colspan` | Make sure the value matches the intended number of columns. |
| Incorrect `rowspan` | Check how many rows the cell should cover. |
| Using tables for page layout | Use CSS Grid or Flexbox. |
| No responsive handling | Add horizontal scrolling when necessary. |
| No clear table title | Use `<caption>` when appropriate. |

## 8. Phase 5 Key Takeaways

Congratulations! Natapos mo ang Phase 5 – HTML Tables.

Sa phase na ito, natutunan natin kung paano gumawa ng structured data tables gamit ang HTML.

Important elements and attributes:

| Element / Attribute | Purpose |
|---|---|
| `<table>` | Main table container. |
| `<tr>` | Table row. |
| `<th>` | Table header cell. |
| `<td>` | Table data cell. |
| `<caption>` | Table title or description. |
| `<thead>` | Header section. |
| `<tbody>` | Main data section. |
| `<tfoot>` | Footer or summary section. |
| `colspan` | Combines columns. |
| `rowspan` | Combines rows. |
| `scope` | Defines the relationship of a header to its row or column. |

---


