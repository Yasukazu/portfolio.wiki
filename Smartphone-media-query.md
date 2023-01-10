```scss
$mobile-bp: 414px;
@media only screen and (orientation: portrait) and (max-width: $mobile-bp), only screen and (orientation: landscape) and (max-height: $mobile-bp) {
	:root {
		font-size: 2.6vmin;
	}

	.grid-contain {
		grid-auto-rows: min-content
						auto
						min-content;
	}
}
```