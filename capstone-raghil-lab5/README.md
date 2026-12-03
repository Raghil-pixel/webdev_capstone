# Foodie – Food Delivery App

## About the Project
Foodie is a responsive food delivery website. A visitor can search for food, browse categories, see featured restaurants, check promo offers and read customer reviews. I built it section by section, writing the HTML first and then the CSS for each part.

---

## Sections I Built
1. **Header** – logo, navigation links, Login and Sign Up buttons
2. **Hero banner** – heading, short text, "Order Now" button and a food photo
3. **Search bar** – location box, category dropdown and Search button
4. **Browse by Category** – six category tiles (Pizza, Burgers, Sushi, Indian, Chinese, Desserts)
5. **Featured Restaurants** – four restaurant cards with photo, cuisine and rating
6. **Promo Offers** – three offer cards
7. **What Our Customers Say** – three testimonial cards
8. **App section and Footer** – download button, email link, social icon and copyright

---

## HTML Tags Used
- Semantic tags: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `address`
- Lists (`ul`, `li`) for the navigation, categories, offers and social links
- A form with `label`, `input`, `select`, `button` and the `required` attribute
- Images with `alt` text
- A "Skip to main content" link

---

## CSS Techniques Used
- **CSS variables** (`:root`) for colors, so one change updates the whole site
- **Flexbox** for the header, hero, search bar and footer
- **CSS Grid** for the category tiles, restaurant cards, offers and reviews
- **Relative units** (`rem` and `%`) with a root font size
- **Hover effects and transitions** on buttons, cards and links
- **Keyframe animation** – the hero text slides up and fades in
- **Gradients and shadows** for the hero, offers and cards

---

## Responsive Design (Breakpoints)
| Screen size | What changes |
|---|---|
| 1024px and below (tablet) | Categories show 3 per row, restaurants show 2 per row |
| 768px and below (small tablet) | Everything becomes one column, header and hero are stacked |
| 480px and below (phone) | Smaller root font size, categories show 2 per row |

---

## Accessibility
- Every image has meaningful `alt` text
- `aria-label` is used on the navigation and social icon link
- Every form field has a `label`
- Skip link lets keyboard users jump to the main content
- Good color contrast between text and background

---

## How to Open the Project
1. Open the folder.
2. Double-click `index.html` to open it in your browser.

---

## Folder Structure
```
capstone-yourname-lab5/
├── index.html
├── style.css
├── README.md
└── images/
    ├── hero.jpg
    ├── pizza.jpg
    ├── burger.jpg
    ├── sushi.jpg
    ├── indian.jpg
    ├── avatar1.jpg
    ├── avatar2.jpg
    └── avatar3.jpg
```

---

## What I Learned
- How to plan a page and build it one section at a time
- How Flexbox and Grid are used for different layouts
- How media queries make a website work on phones and tablets
- How to make a page more accessible with `alt` text, labels and semantic tags
