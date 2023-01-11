```css
counter-reset: section 1;
h2::before {
  counter-increment: section;
  content: "Section " counter(section) ": ";
}
```
