# Dark & Light Theme Toggle 🌗

## Task Overview

This project implements a **Dark and Light Theme Toggle** using **CSS Variables**, **JavaScript**, and **LocalStorage**. The selected theme is saved and persists even after page refresh, ensuring a smooth and user-friendly experience.

This task was completed as part of a **Web Development Internship – Task 13**.

---

## Features

* Toggle between **Dark Mode** and **Light Mode**
* Theme preference is stored using **LocalStorage**
* Uses **CSS Variables** for clean and scalable theme management
* Theme is preserved on page reload
* Smooth transition between themes
* Accessible color contrast for better readability

---

## Technologies Used

* **HTML5** – Structure
* **CSS3 (CSS Variables)** – Styling and theme control
* **JavaScript** – Theme toggle logic and persistence
* **VS Code** – Development environment

---

## Project Structure

```
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## How It Works

1. CSS variables are defined for background, text, and accent colors.
2. Two themes (light and dark) are created using custom properties.
3. JavaScript toggles the theme by updating a `data-theme` attribute.
4. The selected theme is stored in LocalStorage.
5. On page load, the saved theme is applied automatically.

---

## Interview Questions – Key Concepts

### What are CSS Variables?

CSS variables (custom properties) are reusable values defined using `--` that allow dynamic styling and easier theme management across a project.

### How does LocalStorage work?

LocalStorage stores data as key–value pairs in the browser with no expiration date. The data persists even after the page is refreshed or the browser is closed.

### Why store user preferences?

Storing user preferences improves user experience by remembering settings like theme selection, so users don’t have to reconfigure them every time they visit.

### Dark Mode Accessibility Concerns

Key concerns include sufficient color contrast, text readability, reduced eye strain, and consistent color usage across UI components.

### Difference Between Cookies and LocalStorage

Cookies can expire and are sent to the server with every request, while LocalStorage is client-side only, has a larger storage limit, and does not expire automatically.

---

## Screenshots

### Light Mode
<img src="screenshots/light-mode.png" width="600">

### Dark Mode
<img src="screenshots/dark-mode.png" width="600">

---

## Conclusion

This project demonstrates effective theme management, persistence using LocalStorage, and accessibility-aware UI design. It reflects clean coding practices and is suitable for real-world applications.

---

## Author
Majida Kadiri
