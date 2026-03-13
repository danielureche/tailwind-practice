# 🎨 Learning Tailwind CSS

A collection of practice files as I learn **Tailwind CSS** from scratch. Each HTML file covers a specific set of concepts from the framework.

---

## 📁 Files

### `01-display-flexbox-grid.html` — Display, Flexbox & Grid

First practice with Tailwind's layout systems.

**Display:**
- `block`, `inline`, `inline-block`, and `hidden` to control how elements are rendered.

**Flexbox:**
- Flex container with `flex` and direction with `flex-col`.
- Horizontal alignment with `justify-center`, `justify-start`, `justify-end`, `justify-between`, and `justify-around`.
- Vertical alignment with `items-center` and `items-end`.
- Wrapping elements with `flex-wrap`.
- Growth control with `flex-grow` and shrinking with `flex-shrink`.

**Grid:**
- Defining columns with `grid-cols-3` and rows with `grid-rows-3`.
- Cell spacing with `gap-4`.
- Merging cells with `col-span-2` and `row-span-2`.
- Custom fractional columns using `grid-cols-[2fr_1fr]`.
- Alignment inside the grid with `justify-center` and `items-end`.

---

### `02-states-animations.html` — States, Pseudo-classes & Animations

Interactivity and motion in Tailwind.

**States & pseudo-classes:**
- `hover:` to change styles on mouse hover (background color, scale).
- `focus:` to apply styles when an element is focused, such as `focus:ring-4`.
- `active:` for the click state.
- `disabled:` for disabled inputs using `disabled:opacity-50` and `disabled:cursor-not-allowed`.
- `group` and `group-hover:` to style children when hovering over the parent.

**Transitions:**
- `transition-all` with `duration-500` and `ease-in-out` curve.
- Scaling with `hover:scale-105`.

**Built-in animations:**
- `animate-spin` for continuous rotation.
- `animate-bounce` for a bouncing effect.

**Transforms:**
- `rotate-45` to rotate elements.
- `translate-x-full` to slide elements off-screen.
- `fixed` for fixed positioning.

---

### `03-responsive-forms.html` — Responsive Design & Forms

Screen adaptation and form best practices.

**Responsive design:**
- Tailwind breakpoints: `sm:`, `md:`, `lg:` to change styles based on screen size.
- Example: blue background on mobile → red on `sm` → green on `lg`.

**Forms:**
- Text and email inputs with focus styles (`focus:ring-2 focus:ring-blue-500`).
- Visual validation with `invalid:border-red-500` and conditional error messages using the `peer` variant (`peer-invalid:block`).
- Styled select element.
- Input with an SVG icon absolutely positioned inside a `relative` container.
- Full contact form with name, email, and message fields, validation, and a submit button.

---

## 🛠️ Tech Stack

- [Tailwind CSS](https://tailwindcss.com/) via CDN
- [Font Awesome](https://fontawesome.com/) (icons in the animations file)
- Plain HTML5, no JavaScript frameworks

## 🚀 How to Run

Clone the repo and open any `.html` file directly in your browser, or use an extension like **Live Server** in VS Code.

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
# Open any file in your browser
```

---

> Practicing Tailwind CSS to master utility-first design 💪
