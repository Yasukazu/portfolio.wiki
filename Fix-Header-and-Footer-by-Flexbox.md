Thanks to a *Codepen* public example:
<https://codepen.io/anthonyLukes/pen/qBjLdv>
```CSS
html, body {
  height: 100%; /* needed for proper layout */
}

html {
  overflow: visible;
}

body {
  display: flex;
  flex-direction: column;
}

header, footer {
  flex: 1 0 auto;
  background-color: #dcdcdc;
  overflow-y: auto; /* enable to show hidden part with scroll bar */
}

main {
  flex: 1 1 auto;
  position: relative;/* need this to position inner content */
  overflow-y: auto;
}
```