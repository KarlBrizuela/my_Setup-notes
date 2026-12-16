# Phase 6 – HTML Forms


## Table of Contents

- [Lesson 26 – Understanding HTML Forms](#lesson-26--understanding-html-forms)
- [Lesson 27 – Input Types](#lesson-27--input-types)
- [Lesson 28 – Labels and Placeholders](#lesson-28--labels-and-placeholders)
- [Lesson 29 – Radio Buttons and Checkboxes](#lesson-29--radio-buttons-and-checkboxes)
- [Lesson 30 – Select, Textarea and Buttons](#lesson-30--select-textarea-and-buttons)

---

# Lesson 26 – Understanding HTML Forms

## 1. What is an HTML Form?

Ang HTML form ay ginagamit para mangolekta ng information mula sa users.

Kapag may website kang pinapagamit ng login, registration, contact, o feedback feature, kadalasan ay gumagamit ito ng HTML forms.

Halimbawa, sa isang registration form, maaaring hingin ang:
- Full name
- Email address
- Password
- Birthday
- Gender
- Contact number

Ang mga information na ito ay ini-input ng user gamit ang iba't ibang form elements.

## 2. The `<form>` Element

Ang `<form>` ang main container ng mga form controls.

Lahat ng related inputs, labels, buttons, at iba pang form elements ay karaniwang inilalagay sa loob nito.

### Basic Syntax

```html
<form>
    <!-- Form elements go here -->
</form>
```

### Example:

```html
<form>
    <label for="fullname">Full Name:</label>
    <input type="text" id="fullname" name="fullname">

    <br><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <br><br>

    <button type="submit">Submit</button>
</form>
```

Sa example na ito:
- `<form>` – Main container ng form.
- `<label>` – Nagbibigay ng description sa input.
- `<input>` – Ginagamit para tumanggap ng user input.
- `<button>` – Ginagamit para magsagawa ng action, tulad ng form submission.

## 3. Understanding the `action` Attribute

Ang `action` attribute ay tumutukoy kung saan ipapadala ang form data kapag nag-submit ang user.

Example:

```html
<form action="/submit-form">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <button type="submit">Submit</button>
</form>
```

Sa example, ang form data ay ipapadala sa `/submit-form`.

Ang destination na ito ay kailangang may corresponding server-side endpoint para maproseso ang submitted information.

Important: Hindi automatic na nagse-save ng data ang HTML form. Kailangan ng backend o external service para makatanggap at mag-process ng submitted data.

## 4. Understanding the `method` Attribute

Ang `method` attribute ay nagsasabi kung anong HTTP method ang gagamitin sa pagpapadala ng form data.

Dalawang common methods ang:

### A. GET Method

Ang `GET` method ay karaniwang ginagamit kapag kumukuha o naghahanap ng information.

Example:

```html
<form action="/search" method="get">
    <label for="keyword">Search:</label>
    <input type="text" id="keyword" name="keyword">

    <button type="submit">Search</button>
</form>
```

Kapag nag-submit ang user ng keyword na `HTML`, maaaring maging ganito ang URL:

```text
/search?keyword=HTML
```

Characteristics ng GET:
- Ang submitted data ay karaniwang makikita sa URL query string.
- Useful para sa search forms at filters.
- Puwedeng i-bookmark o i-share ang URL kasama ang query.
- Hindi ito angkop para sa sensitive information tulad ng passwords.

### B. POST Method

Ang `POST` method ay karaniwang ginagamit para magsumite ng data na kailangang iproseso o magdulot ng pagbabago sa server.

Example:

```html
<form action="/register" method="post">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <label for="password">Password:</label>
    <input type="password" id="password" name="password">

    <button type="submit">Register</button>
</form>
```

Characteristics ng POST:
- Ang form data ay ipinapadala sa request body, hindi sa URL query string.
- Commonly used sa registration at login submissions.
- Hindi awtomatikong encrypted ang data dahil POST ang method. Gumamit ng HTTPS para maprotektahan ang data habang ipinapadala.

## 5. Understanding the `name` Attribute

Napakahalaga ng `name` attribute sa form controls.

Ito ang ginagamit bilang key o pangalan ng data kapag ipinapadala ang form submission.

Example:

```html
<form action="/register" method="post">
    <input type="text" name="fullname">
    <input type="email" name="email">

    <button type="submit">Submit</button>
</form>
```

Maaaring makatanggap ang server ng data na conceptually ganito:

```text
fullname = John Santos
email = john@example.com
```

Kung walang `name` attribute ang isang form control, karaniwan ay hindi ito isasama sa submitted form data.

## 6. Other Important Form Attributes

| Attribute | Purpose |
|---|---|
| `action` | Destination ng form submission. |
| `method` | HTTP method na gagamitin. |
| `name` | Pangalan ng form control data. |
| `target` | Tinutukoy kung saan ipapakita ang response. |
| `autocomplete` | Kumokontrol sa browser autocomplete behavior. |
| `enctype` | Tinutukoy ang format ng form data kapag nagsu-submit. |

### Example Using Form Attributes

```html
<form
    action="/register"
    method="post"
    autocomplete="on"
>
    <label for="fullname">Full Name:</label>
    <input
        type="text"
        id="fullname"
        name="fullname"
        autocomplete="name"
    >

    <button type="submit">Register</button>
</form>
```

## 7. Understanding Form Submission

Kapag pinindot ng user ang submit button:
1. Kinokolekta ng browser ang successful form controls.
2. Ginagamit ang `name` at value ng bawat included control.
3. Ipinapadala ng browser ang data gamit ang configured HTTP method.
4. Tinatanggap at pinoproseso ng server ang request.
5. Nagbabalik ang server ng response.

Hindi bahagi ng HTML lamang ang buong data-processing workflow. Kailangan ng backend application para sa actual processing, validation, at storage.

### Key Takeaways

- Ang `<form>` ang main container ng form controls.
- Ang `action` ang destination ng submission.
- Ang `method` ang nagtatakda kung GET o POST ang gagamitin.
- Ang `name` ang ginagamit bilang key ng submitted data.
- Kailangan ng backend para maproseso at ma-save ang form data.

---

# Lesson 27 – Input Types

## 1. What is the `<input>` Element?

Ang `<input>` element ay isa sa pinaka-common na form elements sa HTML.

Ginagamit ito para tumanggap ng iba't ibang types ng information mula sa users.

Ang itsura at behavior nito ay nakadepende sa value ng `type` attribute.

Basic syntax:

```html
<input type="text">
```

May iba't ibang input types na puwedeng gamitin depende sa information na kailangan mong kolektahin.

## 2. Text Input

Ang `type="text"` ay ginagamit para sa ordinary text input.

Examples:
- Username
- Full name
- City
- Address

```html
<label for="fullname">Full Name:</label>
<input type="text" id="fullname" name="fullname">
```

Ito ang default type ng `<input>` kapag walang specified na `type` attribute.

## 3. Password Input

Ang `type="password"` ay ginagamit para sa password fields.

Karaniwang tinatakpan ng browser ang characters para hindi madaling makita ang password habang tina-type.

```html
<label for="password">Password:</label>
<input type="password" id="password" name="password">
```

Important: Ang pagtatago ng characters sa screen ay hindi encryption. Kailangan pa rin ng HTTPS at secure backend handling para maprotektahan ang password.

## 4. Email Input

Ang `type="email"` ay ginagamit para sa email addresses.

May built-in browser validation ito para sa basic email format.

```html
<label for="email">Email Address:</label>
<input type="email" id="email" name="email">
```

Example accepted format:

```text
john@example.com
```

Hindi nito ginagarantiya na existing o accessible ang email address. Basic format checking lamang ang ginagawa nito.

## 5. Number Input

Ang `type="number"` ay ginagamit para sa numeric values.

```html
<label for="age">Age:</label>
<input type="number" id="age" name="age">
```

May additional attributes din itong puwedeng gamitin:

```html
<label for="quantity">Quantity:</label>
<input
    type="number"
    id="quantity"
    name="quantity"
    min="1"
    max="100"
    step="1"
>
```

Meaning:
- `min` – Minimum allowed value.
- `max` – Maximum allowed value.
- `step` – Interval ng allowed values.

## 6. Date Input

Ang `type="date"` ay ginagamit para pumili ng date.

```html
<label for="birthday">Birthday:</label>
<input type="date" id="birthday" name="birthday">
```

Ang browser ang magpapakita ng date picker interface kung supported ito.

## 7. Time Input

Ang `type="time"` ay ginagamit para pumili ng oras.

```html
<label for="appointment">Appointment Time:</label>
<input type="time" id="appointment" name="appointment">
```

Useful ito para sa appointment forms at scheduling systems.

## 8. File Input

Ang `type="file"` ay ginagamit para makapili ang user ng file mula sa kanilang device.

```html
<label for="profile">Upload Profile Picture:</label>
<input type="file" id="profile" name="profile">
```

Puwede ring limitahan ang accepted file types gamit ang `accept` attribute.

```html
<label for="document">Upload PDF:</label>
<input
    type="file"
    id="document"
    name="document"
    accept=".pdf"
>
```

Para sa file uploads, karaniwang kailangan ang `POST` method at `enctype="multipart/form-data"`.

Example:

```html
<form action="/upload" method="post" enctype="multipart/form-data">
    <label for="document">Choose a file:</label>
    <input type="file" id="document" name="document">

    <button type="submit">Upload</button>
</form>
```

## 9. Other Useful Input Types

### A. Search

Ginagamit para sa search fields.

```html
<input type="search" name="search" placeholder="Search here...">
```

### B. Tel

Ginagamit para sa telephone number input.

```html
<input type="tel" name="phone" placeholder="Phone number">
```

Hindi nito awtomatikong chine-check kung valid na telephone number ang inilagay.

### C. URL

Ginagamit para sa website addresses.

```html
<input type="url" name="website" placeholder="https://example.com">
```

May basic URL format validation ito.

### D. Range

Ginagamit para pumili ng value gamit ang slider.

```html
<label for="volume">Volume:</label>
<input type="range" id="volume" name="volume" min="0" max="100">
```

### E. Color

Ginagamit para pumili ng color.

```html
<label for="favorite-color">Favorite Color:</label>
<input type="color" id="favorite-color" name="favorite-color">
```

### F. Hidden

Ginagamit para magpadala ng value na hindi ipinapakita bilang visible input sa page.

```html
<input type="hidden" name="form_id" value="registration">
```

Important: Hindi ito security mechanism. Puwedeng makita at baguhin ng users ang hidden input values.

### G. Submit

Ginagamit para mag-submit ng form.

```html
<input type="submit" value="Submit Form">
```

### H. Reset

Ginagamit para ibalik sa initial values ang form controls.

```html
<input type="reset" value="Reset Form">
```

Gamitin ito nang maingat dahil puwedeng mabura ang information na nailagay na ng user.

## 10. Input Type Reference

| Input Type | Purpose |
|---|---|
| `text` | Ordinary text. |
| `password` | Password entry. |
| `email` | Email address. |
| `number` | Numeric values. |
| `date` | Date selection. |
| `time` | Time selection. |
| `file` | File upload selection. |
| `search` | Search input. |
| `tel` | Telephone number. |
| `url` | Website URL. |
| `range` | Slider input. |
| `color` | Color selection. |
| `hidden` | Hidden form value. |
| `submit` | Form submission. |
| `reset` | Reset form controls. |

## 11. Useful Input Attributes

Bukod sa `type`, marami pang attributes ang puwedeng gamitin para kontrolin ang behavior ng input.

### `required`

Ginagawang required ang isang field.

```html
<input type="text" name="fullname" required>
```

### `placeholder`

Nagpapakita ng temporary hint sa loob ng input.

```html
<input type="text" name="username" placeholder="Enter username">
```

### `value`

Nagse-set ng initial value ng input.

```html
<input type="text" name="country" value="Philippines">
```

### `minlength` and `maxlength`

Nagse-set ng minimum at maximum number of characters para sa supported text inputs.

```html
<input
    type="text"
    name="username"
    minlength="3"
    maxlength="20"
>
```

### `min` and `max`

Nagse-set ng allowed minimum at maximum values para sa supported numeric at date-related inputs.

```html
<input type="number" name="age" min="18" max="100">
```

### `readonly`

Pinapayagan ang user na makita at piliin ang value, pero hindi ito basta mae-edit sa normal na interface.

```html
<input type="text" name="account_id" value="ACC-001" readonly>
```

### `disabled`

Hindi pinapagana ang input.

```html
<input type="text" name="username" disabled>
```

Important difference:
- `readonly` – Hindi editable pero karaniwang kasama sa form submission.
- `disabled` – Hindi editable at hindi kasama sa form submission.

### Key Takeaways

Ang `<input>` ay flexible form element na may iba't ibang types.

Piliin ang tamang input type depende sa information na kailangan mong kolektahin. Nakakatulong ito sa user experience, browser behavior, at basic validation.

---

# Lesson 28 – Labels and Placeholders

## 1. What is a Label?

Ang `<label>` element ay ginagamit para magbigay ng pangalan o description sa isang form control.

Mahalaga ito dahil ipinapaliwanag nito kung anong information ang dapat ilagay ng user.

Example:

```html
<label for="username">Username:</label>
<input type="text" id="username" name="username">
```

Sa example:
- `<label>` – Text na nagsasabi kung ano ang input.
- `for="username"` – Nagre-reference sa ID ng input.
- `id="username"` – Unique identifier ng input element.

## 2. Connecting Labels and Inputs

May dalawang common ways para ikonekta ang label sa input.

### A. Using the `for` and `id` Attributes

Ito ang explicit association.

```html
<label for="email">Email Address:</label>
<input type="email" id="email" name="email">
```

Dapat magkapareho ang value ng `for` at `id`.

Kapag kinlik ng user ang label, maaaring ma-focus ang associated input.

### B. Wrapping the Input Inside the Label

Puwede ring ilagay ang input sa loob mismo ng label.

```html
<label>
    Email Address:
    <input type="email" name="email">
</label>
```

Sa ganitong setup, automatic na associated ang label sa nested input.

## 3. Why Are Labels Important?

May ilang importanteng benefits ang paggamit ng labels.

**A. Better Accessibility**

Mas madaling maintindihan ng screen readers kung ano ang purpose ng bawat input.

**B. Better User Experience**

Puwedeng i-click ang label para ma-focus ang associated input.

**C. Clear Instructions**

Mas malinaw sa users kung anong information ang kailangan nilang ilagay.

Best practice: Gumamit ng visible label para sa bawat form control kapag appropriate.

## 4. What is a Placeholder?

Ang `placeholder` attribute ay nagpapakita ng temporary hint sa loob ng input field.

Example:

```html
<input
    type="text"
    name="fullname"
    placeholder="Enter your full name"
>
```

Kapag walang value ang input, makikita ng user ang placeholder text.

Kapag nagsimula nang mag-type ang user, mawawala ang placeholder.

## 5. Difference Between Label and Placeholder

Magkaiba ang purpose ng label at placeholder.

| Label | Placeholder |
|---|---|
| Nagbibigay ng permanent description sa field. | Nagbibigay ng temporary hint. |
| Karaniwang nakikita kahit may input value na. | Nawawala kapag may inilagay nang value. |
| Important para sa accessibility. | Hindi dapat gawing replacement ng label. |
| Ginagamit para tukuyin ang purpose ng field. | Ginagamit para magbigay ng example o format hint. |

### Example:

```html
<label for="email">Email Address:</label>

<input
    type="email"
    id="email"
    name="email"
    placeholder="example@email.com"
>
```

Sa example:
- `Email Address` ang label.
- `example@email.com` ang placeholder.

## 6. Using Labels and Placeholders Together

Recommended na gamitin ang label at placeholder together kung may additional hint na kailangang ipakita.

```html
<form>
    <label for="fullname">Full Name:</label>
    <input
        type="text"
        id="fullname"
        name="fullname"
        placeholder="Juan Dela Cruz"
        required
    >

    <br><br>

    <label for="email">Email Address:</label>
    <input
        type="email"
        id="email"
        name="email"
        placeholder="juan@example.com"
        required
    >

    <br><br>

    <button type="submit">Submit</button>
</form>
```

## 7. Common Mistakes

### Mistake 1: Using Placeholder Instead of Label

Not recommended:

```html
<input type="text" placeholder="Full Name">
```

Mas recommended:

```html
<label for="fullname">Full Name:</label>
<input type="text" id="fullname" name="fullname" placeholder="Juan Dela Cruz">
```

### Mistake 2: Incorrect `for` and `id` Values

Incorrect:

```html
<label for="email">Email:</label>
<input type="email" id="username" name="email">
```

Correct:

```html
<label for="email">Email:</label>
<input type="email" id="email" name="email">
```

### Mistake 3: Duplicate IDs

Hindi dapat magkaroon ng multiple elements na may parehong `id` sa isang HTML document.

Incorrect:

```html
<input id="username" type="text">
<input id="username" type="email">
```

Gumamit ng unique IDs:

```html
<input id="username" type="text">
<input id="email" type="email">
```

### Key Takeaways

- Ang `<label>` ay nagbibigay ng permanent description sa form control.
- Ang `for` attribute ay dapat tumugma sa input `id`.
- Ang `placeholder` ay temporary hint lamang.
- Hindi dapat palitan ng placeholder ang visible label.
- Nakakatulong ang labels para sa accessibility at usability.

---

# Lesson 29 – Radio Buttons and Checkboxes

## 1. What are Radio Buttons?

Ang radio buttons ay ginagamit kapag kailangang pumili ng user ng isang option mula sa isang group.

Halimbawa:
- Gender selection
- Payment method
- Account type
- Delivery option

Gumagamit tayo ng:

```html
<input type="radio">
```

## 2. Basic Radio Button Example

```html
<form>
    <p>Select your account type:</p>

    <input type="radio" id="personal" name="account" value="personal">
    <label for="personal">Personal</label>

    <br>

    <input type="radio" id="business" name="account" value="business">
    <label for="business">Business</label>
</form>
```

Sa example:
- `type="radio"` – Gumagawa ng radio button.
- `name="account"` – Naglalagay sa radio buttons sa iisang group.
- `value` – Value na ipapadala kapag napili ang option.

Dahil pareho ang `name` ng dalawang radio buttons, isa lamang ang puwedeng piliin sa group na ito.

## 3. Understanding the `name` Attribute in Radio Buttons

Napakahalaga ng `name` attribute sa radio buttons.

Kung gusto mong magkaroon ng single-choice group, dapat pareho ang `name` ng options.

Example:

```html
<input type="radio" name="payment" value="cash">
<input type="radio" name="payment" value="card">
<input type="radio" name="payment" value="online">
```

Dahil pare-pareho ang `name="payment"`, isang option lang ang puwedeng piliin.

Kapag magkakaiba ang names, magiging separate groups ang mga ito.

## 4. The `checked` Attribute

Ang `checked` attribute ay ginagamit para magkaroon ng preselected option.

```html
<form>
    <p>Choose your subscription:</p>

    <input type="radio" id="basic" name="plan" value="basic" checked>
    <label for="basic">Basic</label>

    <input type="radio" id="premium" name="plan" value="premium">
    <label for="premium">Premium</label>
</form>
```

Sa example, ang Basic ang selected by default.

## 5. What are Checkboxes?

Ang checkboxes ay ginagamit kapag puwedeng pumili ang user ng isa o higit pang options.

Gumagamit tayo ng:

```html
<input type="checkbox">
```

Common examples:
- Hobbies
- Interests
- Preferred services
- Notification preferences
- Terms and conditions agreement

## 6. Basic Checkbox Example

```html
<form>
    <p>Select your hobbies:</p>

    <input type="checkbox" id="reading" name="hobbies" value="reading">
    <label for="reading">Reading</label>

    <br>

    <input type="checkbox" id="gaming" name="hobbies" value="gaming">
    <label for="gaming">Gaming</label>

    <br>

    <input type="checkbox" id="music" name="hobbies" value="music">
    <label for="music">Listening to Music</label>
</form>
```

Sa example:
- Puwedeng piliin ang Reading.
- Puwedeng piliin ang Gaming.
- Puwedeng piliin ang Listening to Music.
- Puwedeng piliin ang lahat ng options.

Ibig sabihin, hindi limited sa isang choice ang checkboxes.

## 7. Using the `checked` Attribute in Checkboxes

Puwede ring magkaroon ng default selected checkbox.

```html
<form>
    <p>Notification Preferences:</p>

    <input type="checkbox" id="email-notif" name="notifications" value="email" checked>
    <label for="email-notif">Email Notifications</label>

    <br>

    <input type="checkbox" id="sms-notif" name="notifications" value="sms">
    <label for="sms-notif">SMS Notifications</label>
</form>
```

Sa example, selected by default ang Email Notifications.

## 8. Difference Between Radio Buttons and Checkboxes

| Radio Buttons | Checkboxes |
|---|---|
| Single choice sa isang group. | Multiple choices are allowed. |
| Usually ginagamit para sa mutually exclusive options. | Ginagamit para sa independent options. |
| Same `name` ang options sa isang group. | Puwedeng same `name` ang multiple checkboxes para sa related values. |
| Uses `type="radio"`. | Uses `type="checkbox"`. |

## 9. Using `<fieldset>` and `<legend>`

Kapag may group ng related radio buttons o checkboxes, recommended na gamitin ang `<fieldset>` at `<legend>`.

Ang `<fieldset>` ay ginagamit para i-group ang related form controls.

Ang `<legend>` naman ay nagbibigay ng title o description sa group.

Example:

```html
<form>
    <fieldset>
        <legend>Select your payment method:</legend>

        <input type="radio" id="cash" name="payment" value="cash">
        <label for="cash">Cash</label>

        <br>

        <input type="radio" id="card" name="payment" value="card">
        <label for="card">Credit Card</label>

        <br>

        <input type="radio" id="online" name="payment" value="online">
        <label for="online">Online Payment</label>
    </fieldset>
</form>
```

Benefits:
- Mas organized ang related form controls.
- Mas malinaw ang context ng choices.
- Nakakatulong sa accessibility.

### Key Takeaways

- Radio buttons = One choice per group.
- Checkboxes = Multiple choices allowed.
- `name` ang ginagamit para tukuyin ang radio button group.
- `value` ang value na ipapadala kapag selected.
- `checked` ang ginagamit para sa default selection.
- `<fieldset>` at `<legend>` ay tumutulong para i-group ang related controls.

---

# Lesson 30 – Select, Textarea and Buttons

## 1. Understanding the `<select>` Element

Ang `<select>` element ay ginagamit para gumawa ng dropdown list.

Useful ito kapag gusto mong pumili ang user mula sa predefined list of options.

Examples:
- Country selection
- Course selection
- Department selection
- Payment method
- Product category

### Basic Syntax

```html
<select name="country">
    <option value="philippines">Philippines</option>
    <option value="japan">Japan</option>
    <option value="canada">Canada</option>
</select>
```

Sa example:
- `<select>` – Main dropdown container.
- `<option>` – Individual choices.
- `value` – Data value na ipapadala kapag napili ang option.

## 2. Using Labels with Select

Mas recommended na lagyan ng label ang dropdown para malinaw ang purpose nito.

```html
<label for="course">Select Course:</label>

<select id="course" name="course">
    <option value="bsit">BSIT</option>
    <option value="bscs">BSCS</option>
    <option value="bshm">BSHM</option>
</select>
```

## 3. The `selected` Attribute

Ang `selected` attribute ay ginagamit para magtakda ng default selected option.

```html
<select name="country">
    <option value="philippines" selected>Philippines</option>
    <option value="japan">Japan</option>
    <option value="canada">Canada</option>
</select>
```

Sa example, Philippines ang selected by default.

## 4. The `disabled` Attribute in Options

Puwede mong gamitin ang `disabled` para hindi mapili ang isang option.

Commonly ginagamit ito sa placeholder option.

```html
<label for="department">Choose Department:</label>

<select id="department" name="department">
    <option value="" disabled selected>Select a department</option>
    <option value="it">Information Technology</option>
    <option value="hr">Human Resources</option>
    <option value="finance">Finance</option>
</select>
```

Sa example:
- Ang first option ay instruction lamang.
- Hindi ito puwedeng piliin bilang normal na selection.
- Kailangan pumili ng actual department ang user.

## 5. The `multiple` Attribute

Ang `multiple` attribute ay nagpapahintulot sa user na pumili ng higit sa isang option.

```html
<label for="skills">Select Skills:</label>

<select id="skills" name="skills" multiple>
    <option value="html">HTML</option>
    <option value="css">CSS</option>
    <option value="javascript">JavaScript</option>
    <option value="python">Python</option>
</select>
```

Note: Ang multiple selection behavior ay maaaring magkaiba depende sa browser at operating system. Sa desktop, madalas gumamit ng Ctrl o Command habang pumipili ng multiple options.

## 6. The `<optgroup>` Element

Ang `<optgroup>` ay ginagamit para i-group ang related options sa loob ng dropdown.

Example:

```html
<label for="course">Choose Course:</label>

<select id="course" name="course">
    <optgroup label="Technology">
        <option value="bsit">BSIT</option>
        <option value="bscs">BSCS</option>
    </optgroup>

    <optgroup label="Business">
        <option value="bsba">BSBA</option>
        <option value="bshm">BSHM</option>
    </optgroup>
</select>
```

Nakakatulong ito kapag maraming options at kailangan silang i-organize into categories.

---

## 7. Understanding the `<textarea>` Element

Ang `<textarea>` ay ginagamit para tumanggap ng longer text input.

Hindi tulad ng ordinary text input na karaniwang single-line, ang textarea ay puwedeng magkaroon ng multiple lines.

Common examples:
- Comments
- Messages
- Feedback
- Description
- Address
- Suggestions

### Basic Syntax

```html
<textarea name="message"></textarea>
```

### Example with Label

```html
<label for="message">Your Message:</label>

<textarea
    id="message"
    name="message"
    rows="5"
    cols="40"
></textarea>
```

Sa example:
- `rows` – Initial number of visible text rows.
- `cols` – Approximate visible width in character columns.

## 8. Using Placeholder in Textarea

Puwede ring gumamit ng placeholder sa textarea.

```html
<label for="message">Your Message:</label>

<textarea
    id="message"
    name="message"
    rows="5"
    placeholder="Write your message here..."
></textarea>
```

Ang placeholder ay temporary hint lamang at hindi replacement ng label.

## 9. Other Useful Textarea Attributes

### `required`

Ginagawang required ang textarea.

```html
<textarea name="message" required></textarea>
```

### `minlength`

Nagse-set ng minimum number of characters.

```html
<textarea name="message" minlength="10"></textarea>
```

### `maxlength`

Nagse-set ng maximum number of characters.

```html
<textarea name="message" maxlength="500"></textarea>
```

### `readonly`

Pinapayagan ang user na makita at piliin ang text pero hindi ito basta mae-edit.

```html
<textarea name="terms" readonly>
These are the terms and conditions.
</textarea>
```

Important: Ang initial text ng `<textarea>` ay inilalagay sa pagitan ng opening at closing tags, hindi sa `value` attribute.

Correct:

```html
<textarea name="message">Hello!</textarea>
```

Incorrect:

```html
<textarea name="message" value="Hello!"></textarea>
```

---

## 10. Understanding HTML Buttons

Ang `<button>` element ay ginagamit para gumawa ng clickable button.

Common uses:
- Submit forms
- Reset forms
- Trigger actions
- Open interfaces through JavaScript

Basic syntax:

```html
<button>Click Me</button>
```

Pero kapag ginagamit sa loob ng form, mahalagang maintindihan ang `type` attribute.

## 11. Button Types

May tatlong common button types:

### A. Submit Button

Ang `type="submit"` ay ginagamit para i-submit ang form.

```html
<button type="submit">Submit Form</button>
```

Kapag kinlik ito, magti-trigger ito ng form submission.

### B. Reset Button

Ang `type="reset"` ay ginagamit para ibalik sa initial values ang form controls.

```html
<button type="reset">Reset Form</button>
```

### C. Button

Ang `type="button"` ay ordinary button na walang automatic form submission behavior.

```html
<button type="button">Click Me</button>
```

Karaniwang ginagamit ito kasama ng JavaScript para magsagawa ng custom actions.

## 12. Difference Between Button Types

| Button Type | Purpose |
|---|---|
| `submit` | Nagse-submit ng form. |
| `reset` | Ibinabalik sa initial values ang form controls. |
| `button` | Ordinary button para sa custom actions. |

Important: Kapag nasa loob ng form ang `<button>` at walang specified na `type`, ang default behavior nito ay karaniwang submit. Kaya magandang practice na laging maglagay ng explicit `type`.

---

# 13. Complete Registration Form Example

Ngayon, pagsasamahin natin ang mga concepts mula sa Phase 6 para makabuo ng isang complete HTML registration form.

Gagamit tayo ng:
- Text input
- Email input
- Password input
- Date input
- Radio buttons
- Checkboxes
- Select dropdown
- Textarea
- Submit button
- Reset button
- Labels and placeholders

### Complete HTML Code

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Registration Form</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            padding: 30px;
        }

        form {
            max-width: 500px;
            margin: auto;
            padding: 25px;
            background-color: white;
            border-radius: 8px;
        }

        h1 {
            text-align: center;
        }

        label {
            display: block;
            margin-top: 15px;
            margin-bottom: 5px;
        }

        input,
        select,
        textarea {
            width: 100%;
            padding: 10px;
            box-sizing: border-box;
        }

        input[type="radio"],
        input[type="checkbox"] {
            width: auto;
        }

        .choice-label {
            display: inline;
            margin-right: 15px;
        }

        textarea {
            resize: vertical;
        }

        button {
            padding: 10px 15px;
            margin-top: 20px;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <h1>Registration Form</h1>

    <form action="/register" method="post">

        <label for="fullname">Full Name:</label>
        <input
            type="text"
            id="fullname"
            name="fullname"
            placeholder="Enter your full name"
            required
        >

        <label for="email">Email Address:</label>
        <input
            type="email"
            id="email"
            name="email"
            placeholder="example@email.com"
            required
        >

        <label for="password">Password:</label>
        <input
            type="password"
            id="password"
            name="password"
            minlength="8"
            required
        >

        <label for="birthday">Birthday:</label>
        <input
            type="date"
            id="birthday"
            name="birthday"
        >

        <fieldset>
            <legend>Gender:</legend>

            <input
                type="radio"
                id="male"
                name="gender"
                value="male"
            >
            <label for="male" class="choice-label">Male</label>

            <input
                type="radio"
                id="female"
                name="gender"
                value="female"
            >
            <label for="female" class="choice-label">Female</label>
        </fieldset>

        <label for="course">Select Course:</label>
        <select id="course" name="course" required>
            <option value="" disabled selected>Select a course</option>
            <option value="bsit">BSIT</option>
            <option value="bscs">BSCS</option>
            <option value="bshm">BSHM</option>
            <option value="bsba">BSBA</option>
        </select>

        <fieldset>
            <legend>Interests:</legend>

            <input
                type="checkbox"
                id="coding"
                name="interests"
                value="coding"
            >
            <label for="coding" class="choice-label">Coding</label>

            <input
                type="checkbox"
                id="design"
                name="interests"
                value="design"
            >
            <label for="design" class="choice-label">Design</label>

            <input
                type="checkbox"
                id="gaming"
                name="interests"
                value="gaming"
            >
            <label for="gaming" class="choice-label">Gaming</label>
        </fieldset>

        <label for="message">Additional Information:</label>
        <textarea
            id="message"
            name="message"
            rows="5"
            placeholder="Tell us more about yourself..."
        ></textarea>

        <input
            type="checkbox"
            id="terms"
            name="terms"
            value="accepted"
            required
        >
        <label for="terms" class="choice-label">
            I agree to the terms and conditions.
        </label>

        <br>

        <button type="submit">Register</button>
        <button type="reset">Clear Form</button>

    </form>

</body>
</html>
```

## 14. Understanding the Complete Project

### A. Personal Information

```html
<input type="text" name="fullname" required>
<input type="email" name="email" required>
<input type="password" name="password" required>
<input type="date" name="birthday">
```

Ginagamit ang iba't ibang input types depende sa information na hinihingi.

### B. Radio Buttons

```html
<input type="radio" name="gender" value="male">
<input type="radio" name="gender" value="female">
```

Pareho ang `name` para isang option lang ang mapili sa group.

### C. Dropdown

```html
<select name="course">
    <option value="bsit">BSIT</option>
    <option value="bscs">BSCS</option>
</select>
```

Ginagamit ito para pumili mula sa predefined options.

### D. Checkboxes

```html
<input type="checkbox" name="interests" value="coding">
<input type="checkbox" name="interests" value="design">
```

Puwedeng pumili ng multiple interests.

### E. Textarea

```html
<textarea name="message"></textarea>
```

Ginagamit para sa longer text input.

### F. Buttons

```html
<button type="submit">Register</button>
<button type="reset">Clear Form</button>
```

Ang Register button ay nagse-submit ng form. Ang Clear Form button naman ay nagre-reset ng form controls.

## 15. Important Notes About the Example

Ang registration form na ito ay frontend structure lamang.

Para gumana ang actual registration process, kailangan ng backend endpoint na makakatanggap at magpo-process ng submitted information.

Sa example, `/register` ang action destination, pero hindi ito automatic na existing endpoint.

Kailangan ding tandaan:
- Hindi sapat ang HTML validation para sa security.
- Dapat i-validate ulit ang submitted data sa server.
- Dapat secure ang password handling.
- Gumamit ng HTTPS sa production.
- Huwag mag-store ng passwords bilang plain text.
- Ang `required`, `minlength`, at iba pang validation attributes ay hindi kapalit ng backend validation.

---

# 16. HTML Forms Best Practices

Kapag gumagawa ng forms para sa real-world websites, tandaan ang mga sumusunod:

**1. Always Use Labels**

Maglagay ng clear labels para malaman ng users kung anong information ang hinihingi.

**2. Choose the Correct Input Type**

Gamitin ang `email` para sa email addresses, `password` para sa passwords, at `date` para sa date selection.

**3. Use the `name` Attribute**

Kailangan ito para maisama ang form control sa submitted data.

**4. Use Required Fields Carefully**

Gawing required lamang ang fields na talagang kailangan.

**5. Group Related Controls**

Gumamit ng `<fieldset>` at `<legend>` para sa related radio buttons at checkboxes.

**6. Provide Clear Instructions**

Gumamit ng helpful labels at placeholders kung kinakailangan.

**7. Use the Correct Button Type**

Laging tukuyin kung `submit`, `reset`, o `button` ang intended behavior.

**8. Validate User Input**

Gumamit ng HTML validation attributes para sa basic browser-side validation at server-side validation para sa actual data processing.

**9. Protect User Information**

Gumamit ng HTTPS at secure backend handling, lalo na para sa passwords at personal information.

**10. Make Forms Accessible**

Siguraduhing may associated labels ang controls at madaling gamitin ang form gamit ang keyboard.

---

# 17. Common HTML Form Mistakes

| Mistake | Better Practice |
|---|---|
| Missing `name` attributes | Add a meaningful name to controls that should be submitted. |
| Placeholder used as label | Use a proper `<label>` element. |
| Incorrect radio button names | Use the same name for options in one group. |
| Missing input types | Choose the correct input type. |
| Buttons without explicit types | Specify `submit`, `reset`, or `button`. |
| Missing labels | Associate every form control with a label when appropriate. |
| Assuming HTML saves data | Connect the form to a backend or service. |
| Trusting browser validation alone | Validate data on the server too. |
| Using POST as encryption | Use HTTPS to protect data in transit. |

---

# 18. Phase 6 Key Takeaways

Congratulations! Natapos mo ang Phase 6 – HTML Forms.

Sa phase na ito, natutunan natin kung paano gumawa ng forms at iba't ibang form controls para makatanggap ng information mula sa users.

Important HTML elements:

| Element | Purpose |
|---|---|
| `<form>` | Main form container. |
| `<input>` | Accepts different types of user input. |
| `<label>` | Provides a description for a form control. |
| `<select>` | Creates a dropdown list. |
| `<option>` | Defines an option in a dropdown. |
| `<textarea>` | Accepts multi-line text. |
| `<button>` | Creates a clickable button. |
| `<fieldset>` | Groups related form controls. |
| `<legend>` | Provides a title for a fieldset. |

Important attributes:

| Attribute | Purpose |
|---|---|
| `type` | Defines the input or button type. |
| `name` | Defines the submitted data key. |
| `value` | Defines the submitted value. |
| `id` | Unique identifier of an element. |
| `for` | Connects a label to an element ID. |
| `placeholder` | Displays a temporary hint. |
| `required` | Makes a field mandatory. |
| `checked` | Preselects a radio button or checkbox. |
| `selected` | Preselects a dropdown option. |
| `disabled` | Disables a form control. |
| `readonly` | Prevents normal editing of a value. |
| `min` / `max` | Defines minimum and maximum values. |
| `minlength` / `maxlength` | Defines text length limits. |

---

