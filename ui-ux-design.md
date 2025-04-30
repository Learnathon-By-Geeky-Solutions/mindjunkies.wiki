# 🎨 UI/UX Design

The **Mindjunkies** platform is built with a strong focus on clean, responsive, and interactive user experiences. We combine modern frontend tools and server-side rendering to offer a fast, seamless interface for both desktop and mobile users.

---

## 🧰 Frontend Stack

| Tool/Framework | Purpose                                      |
|----------------|----------------------------------------------|
| **Jinja Templates** | Server-side HTML rendering via Django      |
| **HTMX**         | Dynamic content loading without full reloads |
| **Tailwind CSS** | Utility-first styling for consistent layout |
| **DaisyUI**      | Prebuilt Tailwind UI components for speed   |

---

## ✨ Design Principles

- **Minimalist & Clean** — Simple layouts with whitespace
- **Responsive First** — Tailwind ensures seamless mobile/tablet/desktop support
- **Accessible** — Keyboard friendly, semantic HTML, and screen reader support
- **Brand Consistency** — DaisyUI ensures consistent color schemes, buttons, and inputs

---

## ⚡ HTMX Integration

HTMX is used extensively to enhance interactivity:

- Modal-based forms (`hx-get`, `hx-post`)
- Live enrollment updates
- Search, sort, and pagination without full reloads

Example:
```html
<a hx-get="/courses/{{ course.slug }}/details" hx-target="#modal-body" class="btn btn-primary">View Details</a>
```

---

## 🎨 Theming with DaisyUI

DaisyUI gives us:
- Predefined themes (dark/light)
- Buttons, alerts, tabs, cards, navbars
- RTL & accessibility support

We’ve applied a consistent theme via Tailwind config:
```js
  daisyui: {
    themes: ["dark", "light"]
  },
```
> We’ve adopted a **progressive enhancement approach** — so everything works even without JavaScript, but becomes dynamic with HTMX.

Mindjunkies is designed to be a delightful experience — from enrollment to course completion.