# 🍰 Spacing System

## Spacing System

Every designer knows how important spacing is. Every web designer knows how difficult it can be to maintain more or less equal spacing when your site grows and constantly changes.

A spacing system has been implemented to maintain consistency between padding and margins, facilitate easier maintenance, and make it easier to create responsive websites.

{% embed url="https://github.com/skywardpro/spacing-system/" %}

The idea of spacing system is to have some values which will describe at least 99% of all spacings. For easier understanding let’s take some “m”(medium) size which would be normal/regular value. So “l” (large) would be bigger than “m”, “xl” bigger than “l”, “2xl” bigger than “xl” and so one. The same logic in another side (s, xs, 2xs, 3xs etc.). The logic is familiar for anyone cause we all wearing clothing :)

Using “p” (padding) and “m” (margin) we can easily define the CSS property and the direction we define by adding letter (or without it - all sides).

But what if we want different spacing for different resolution? Well we just need to add “\_\__query_” to the end of class.

A quick example:

```css
class="pt-s pt-m__tablet pt-l__desktop pt-xl__fullhd m-0 m-s__tablet mb-xl__desktop"
```

Such a method allows you to quickly create flexible paddings and margins for any element at any resolution.

### Default Values

```sass
$space-values: (
	"auto": auto !important,
	"0": 0 !important,
	"5xs": 0.2rem !important,
	"4xs": 0.4rem !important,
	"3xs": 0.8rem !important,
	"2xs": 1.2rem !important,
	"xs": 1.6rem !important,
	"s": 2rem !important,
	"m": 2.4rem !important,
	"l": 3.2rem !important,
	"xl": 4rem !important,
	"2xl": 5.6rem !important,
	"3xl": 7.2rem !important,
	"4xl": 8.8rem !important,
	"5xl": 12rem !important,
) !default;
```

### Build Spacing System

Generate Spacing System partial .css file /assets/css/src/spacing-system/\_spacing-system.css.

<pre class="language-bash"><code class="lang-bash"><strong>npm run build:spacing-system
</strong></code></pre>
