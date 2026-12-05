<p align="center">
  <img src="assets/images/logo.png" alt="Oviya Logo"  />
</p>

# Oviya - A fast, distraction-free WordPress theme for developers and technical writers.

> A thoughtfully designed, high performance WordPress theme built for writers, developers, and independent creators who value a focused reading experience. It puts the reading experience first: clean typography, excellent code blocks, dark mode, useful navigation, and a distraction free layout, without the bloat of a typical multipurpose theme.

[![WordPress Compatibility](https://img.shields.io/badge/WordPress-6.0%2B-blue.svg)](https://wordpress.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/nikhildevre/oviya/blob/main/LICENSE)
[![PHP Version](https://img.shields.io/badge/PHP-7.4%2B-purple.svg)](https://php.net)

Developed by **[Nikhil Devre](https://www.nikhildevre.com)** under **[Apur Group](https://www.apurgroup.com)** as a clean, production-ready publishing platform.

<br><br>
---
<!-- 
**[Live Demo](#) · [Download](#) · [Documentation](#)**
--->

## 🚀 Key Features

### Built for technical content

- 💻 **Beautiful code blocks** — Designed for tutorials, documentation, and developer blogs.
- 📑 **Table of contents** — Make long-form articles easier to navigate.
- 🔗 **Related posts** — Help readers discover more of your content.
- 🗂️ **Category navigation** — Organize technical content into clear sections.

### Focused reading experience

- 🌙 **Light & dark mode** — Comfortable reading in any environment.
- 📖 **Distraction free layout** — Content-first two-column design with an optional sidebar.
- 📱 **Responsive** — Designed for desktop, tablet, and mobile.
- 🔎 **Integrated search** — Help readers find what they're looking for.

### Lightweight by design

- ⚡ Minimal CSS & JavaScript
- 🧩 Clean, modular PHP templates
- ♿ Semantic HTML and accessibility conscious markup
- 🌍 Translation ready
- 🔧 WordPress native architecture

No visual builder required. No unnecessary framework. No theme bloat.

<!-- 
---

## 👀 See Oviya in Action

### Technical Blog

![Oviya technical blog](screenshots/blog.png)

A focused reading experience for tutorials, engineering articles, and long-form technical writing.

### Dark Mode

![Oviya dark mode](screenshots/dark-mode.png)

Switch between light and dark modes for comfortable reading day or night.

### Code-Heavy Articles

![Oviya code blocks](screenshots/code-blocks.png)

Syntax-highlighted code blocks make programming tutorials and documentation easy to follow.


> **Tip:** Replace the screenshot paths above with the actual screenshots you add to the repository.
-->

<br><br>
---
## 🛠️ Technical Architecture & Stack

This theme is built following modern WordPress development standards:
* **PHP / WordPress Core:** Custom template hierarchy leveraging clean, modular PHP templates.
* **Asset Management:** Clean separation of concerns with styles managed in `assets/css/oviya.css` and enqueued properly via `functions.php`.
* **Accessibility & SEO:** Semantic HTML5 markup, translation-ready structure, and custom logo/menu support.

<br><br>
---

## 📦 Installation

### Option 1 — Download a Release

1. Download the latest `oviya.zip` from [Releases](../../releases).
2. Open your WordPress dashboard.
3. Go to **Appearance → Themes → Add New → Upload Theme**.
4. Upload `oviya.zip`.
5. Click **Install Now**.
6. Activate Oviya.

### Option 2 — Clone the Repository

```
git clone https://github.com/nikhildevre/oviya.git
```
Copy the theme into:

```
wp-content/themes/oviya
```
Then activate Oviya from the WordPress dashboard.

<br><br>
---

## 💻 Code Syntax Highlighting

Oviya includes built-in support for IDE-style code syntax highlighting using [Highlight.js](https://highlightjs.org/). 

To add a code block in your blog posts:

1. Use a standard code block or a **Custom HTML** block in the WordPress editor.
2. Wrap your source code inside standard `<pre><code>` tags.

```html
<pre><code>
// Your code goes here
const greeting = "Hello, World!";
console.log(greeting);
</code></pre>
```

<br><br>
---
## <img src="assets/images/mathjax_icon.svg" width="32" height="32" alt="MathJax icon"> MathJax to display mathematical equations and formulas

In your code block, if you want to write the expression $$E = mc^2$$

write the following HTML:

```html
<pre><code>
  \(E = mc^2\).
</code></pre>
```

MathJax will render the expression as a properly formatted mathematical equation.

---

Another example:

LaTeX input:

```html
<pre><code>
\frac{-b \pm \sqrt{b^2-4ac}}{2a}
</code></pre>
```

Rendered output:
$$
x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}
$$


<br><br>
---

## 🛠️ Development

Clone the repository:
```
git clone https://github.com/nikhildevre/oviya.git
cd oviya
```
The theme follows a conventional WordPress PHP template structure with assets separated into the assets directory.

See [CONTRIBUTING.md](https://github.com/nikhildevre/oviya/blob/main/CONTRIBUTING.md) for development and contribution guidelines.

<br><br>
---
## 🤝 Contributing

Oviya is open source and contributions are welcome.

You can help by:

- 🐛 Reporting bugs
- 💡 Suggesting improvements
- 🎨 Improving styles or templates
- ♿ Improving accessibility
- 🌍 Adding translations
- 📝 Improving documentation
- 🔧 Submitting pull requests

Please read [CONTRIBUTING.md](https://github.com/nikhildevre/oviya/blob/main/CONTRIBUTING.md) before submitting a contribution.

<br><br>
---

## 💬 Feedback
Using Oviya on your website?

I'd love to hear what you're building.

- **Found a bug?** Open an issue
- **Have an idea?** Start a discussion
- **Built something with Oviya?** Share it with the community.

<br><br>
---

## 🙏 Acknowledgments

* Inspired by and design concepts adapted from the [Chirpy Jekyll Theme](https://github.com/cotes2020/jekyll-theme-chirpy).

<br><br>
---

## 📄 License

This project is open-source software licensed under the [MIT License](https://github.com/nikhildevre/oviya/blob/main/LICENSE). 

Copyright (c) 2026 Apur Group & Nikhil Devre.