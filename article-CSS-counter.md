```css
counter-reset: article 1;
article > h3::before {
  counter-increment: article;
  content: "A-" counter(article) ": ";
}
```
