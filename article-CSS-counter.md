```css
counter-reset: article 1;
h2::before {
  counter-increment: article;
  content: "Article " counter(article) ": ";
}
```
