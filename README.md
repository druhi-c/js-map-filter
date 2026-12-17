# Student Records

A web page that shows student records as cards and lets you search them by name.

## Features

- Student details (name, marks, class, address) stored in an array of objects
- Cards created dynamically with `map()`
- Real-time name search with `filter()`, not case-sensitive
- "No student found" message when nothing matches
- Layout adjusts to smaller screens

## Files

| File | Purpose |
|---|---|
| `index.html` | Page structure: header, search box and card container |
| `style.css` | Styling and responsive card grid |
| `script.js` | Student data, card rendering and search |

## How to run

1. Keep all the files in the same folder.
2. Open `index.html` in a web browser.

## How it works

1. When the page loads, `showStudents()` displays every student.
2. Typing in the search box (or clicking **Search**) calls `searchStudents()`.
3. `filter()` keeps the students whose names contain the typed text.
4. `showStudents()` redraws the cards with that result.