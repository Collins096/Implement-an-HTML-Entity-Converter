# HTML Entity Converter

A simple JavaScript function that converts special characters in a string into their corresponding HTML entities.

---

# Overview

In HTML, certain characters have special meanings and cannot be used directly in text content. This project solves that by converting those characters into safe HTML entities.

---

# Special Characters Handled

| Character | HTML Entity |
| --------- | ----------- |
| &         | `&amp;`     |
| <         | `&lt;`      |
| >         | `&gt;`      |
| "         | `&quot;`    |
| '         | `&apos;`    |

---

# Function

```javascript id="h2k8d1"
function convertHTML(str) {
  const entities = {
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&apos;"
  };

  return str.replace(/[&<>"']/g, char => entities[char]);
}
```

---

# How It Works

## 1. Entity Mapping

An object stores all character-to-HTML-entity mappings:

```javascript id="a7m2qp"
const entities = {
  "&": "&amp;",
  "<": "&lt;",
  ">": "&gt;",
  '"': "&quot;",
  "'": "&apos;"
};
```

---

## 2. Finding Special Characters

The regex:

```javascript id="b9n4xr"
[&<>"']
```

means:

* Match any of these characters: `& < > " '`

The `g` flag ensures all occurrences are replaced.

---

## 3. Replacing Characters

Each matched character is replaced using:

```javascript id="c5t8yw"
char => entities[char]
```

Example:

* `&` → `&amp;`
* `<` → `&lt;`

---

# Example Usage

```javascript id="d3p7zn"
console.log(convertHTML("Dolce & Gabbana"));
// Dolce &amp; Gabbana

console.log(convertHTML("Hamburgers < Pizza < Tacos"));
// Hamburgers &lt; Pizza &lt; Tacos

console.log(convertHTML("Sixty > twelve"));
// Sixty &gt; twelve

console.log(convertHTML('Stuff in "quotes"'));
// Stuff in &quot;quotes&quot;

console.log(convertHTML("Schindler's List"));
// Schindler&apos;s List
```

---

# Output Examples

### Input:

```javascript id="e6q2vm"
"Dolce & Gabbana"
```

### Output:

```javascript id="f1w9kc"
"Dolce &amp; Gabbana"
```

---

### Input:

```javascript id="g8r3td"
"<>"
```

### Output:

```javascript id="h5n2zp"
"&lt;&gt;"
```

---

# Key Concepts Used

* JavaScript functions
* Objects (key-value mapping)
* Regular expressions
* String replacement (`replace`)
* Arrow functions

---

# How to Run

1. Save the file as `index.js`
2. Run using Node.js:

```bash id="j4x7mw"
node index.js
```

---

# Learning Outcome

By completing this project, you learn how to:

* Handle special characters in strings
* Use regex for pattern matching
* Use lookup objects for fast replacement
* Work with `replace()` and callback functions

---

# License

This project is open-source and free to use.
