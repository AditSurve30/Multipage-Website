# 🌐 Responsive Multipage Website (HTML, CSS, JavaScript)

A modern, **responsive multipage website** built using **HTML5**, **CSS3 (Flexbox + Grid)**, and **vanilla JavaScript**. It includes smooth scrolling, mobile navigation, and form validation to create a functional and elegant front-end experience.

---

## ✨ Features

* 📱 **Fully Responsive Design** — Works seamlessly across desktop, tablet, and mobile devices.
* 🧭 **Multiple Pages** — Home, About, Services, and Contact.
* 🎨 **Modern Layout** — Built with Flexbox and CSS Grid.
* ⚙️ **Dynamic Interactions** — Smooth scrolling and mobile menu toggle.
* 📨 **Form Validation** — Ensures valid and complete user input on the contact page.
* ⚡ **Lightweight** — Built with pure HTML, CSS, and JavaScript (no frameworks).

---

## 🧩 Tech Stack

* **HTML5** — Semantic structure for better SEO and accessibility.
* **CSS3** — Layout using Flexbox and Grid, with smooth transitions.
* **JavaScript (ES6)** — Interactive form validation and mobile menu.

---

## 🚀 Getting Started

### 1. Clone or Download

```bash
git clone https://github.com/yourusername/multipage-website.git
cd multipage-website
```

Or download and extract the zip file.

### 2. Run Locally

Simply open the `index.html` file in your browser, **or** run a local server (recommended for smooth routing and testing):

```bash
python -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080).

---

## 🧱 Project Structure

```
📁 multipage-website
├── 📄 index.html        # Home page
├── 📄 about.html        # About page
├── 📄 services.html     # Services page
├── 📄 contact.html      # Contact page (with form)
├── 🎨 style.css         # Shared stylesheet
└── ⚙️ script.js         # JavaScript (menu toggle + form validation)
```

---

## 🧠 Key Functionalities

### ✅ **Smooth Scrolling**

The entire site uses `scroll-behavior: smooth;` in CSS for seamless navigation.

### ✅ **Responsive Navigation**

A hamburger menu appears on smaller screens. Clicking it toggles the visibility of navigation links.

### ✅ **Form Validation**

The JavaScript checks for:

* Required fields not left empty
* Valid email format
* Displays alert messages for feedback

---

## 🧰 Customization

You can modify colors and fonts in the `:root` section of `style.css`:

```css
:root {
  --accent-color: #00b894;
  --text-color: #333;
  --background-dark: #111;
}
```

---

## 🧠 Future Improvements

* 🌗 Add dark/light theme toggle
* 💬 Add success message popup instead of alert
* 📷 Add portfolio/gallery section
* 🌍 Add page transition animations

---

## 📦 Deployment

Host on any static web hosting platform such as:

* **GitHub Pages**
* **Netlify**
* **Vercel**
* **Cloudflare Pages**

---

## 📝 License

This project is open-source and available under the **MIT License**.

---

**Author:** You (replace with your name)

Enjoy your clean, responsive, multipage website! 🚀
