<div align="center">

# 🌻 Divine Alignment Coaching

**Static multi-page web experience for coaching with Mumbi Figl**

*Zero build step · Embedded CSS & vanilla JS · Accessible by default*

[Sessions](./sessions.html) · [Offers](./offers.html) · [Attachment Quiz](./quiz.html) · [Journal](./blog.html) · [About](./about.html)

</div>

---

## ✨ What’s Inside

| Page | Purpose | Highlights |
| :--- | :--- | :--- |
| `index.html` | Landing page | Navigation hub & brand entry point |
| `about.html` | Coach bio & pillars | Heal, Align, Maintain + direct 1:1 & quiz CTAs |
| `sessions.html` | 1:1 booking | Single sessions & packages ($95–$510) with banner cards |
| `offers.html` | Programs & pathways | Custom SVG icons for 5 coaching tracks |
| `quiz.html` | Attachment quiz | 12 interactive questions, blend/tie logic, score breakdown |
| `blog.html` | Essays & notes | Filtering, search, and an accessible reader modal |
| `terms.html` | Terms of Service | Scope disclaimer, booking & conduct terms |
| `privacy.html` | Privacy Policy | Data handling & removal requests |

---

## 🛠️ Architecture & Polish

- **Self-contained pages:** Styles and scripts live directly inside each `.html` file—no bundler, runtime, or framework lock-in.
- **Newsletter pipeline:** `#newsletter-form` posts JSON to FormSubmit AJAX with a `.hp-field` honeypot, `file://` fallback, disabled submit state, and toast notifications.
- **Accessibility & safety:** Responsive menus synced with `aria-expanded`, `:focus-visible` rings, DOM-safe rendering (`createElement` / `replaceChildren`), and `Escape` + focus restoration on modals.

---

## 🚀 Preview & Assets

```bash
python3 -m http.server 8080

Open http://localhost:8080/about.html (or any route above) so fetch() newsletter calls behave like production. Keep ./static/img/ and ./static/logo/ intact relative to the HTML files.

📩 Connect
Email: davynyakinyua@gmail.com