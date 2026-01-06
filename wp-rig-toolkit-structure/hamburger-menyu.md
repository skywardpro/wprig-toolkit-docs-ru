# 🍔 Hamburger Меню

В WP Rig Toolkit обычное меню с .svg иконкой было заменено встроенным "гамбургер" меню. Таким образом вы изначально получается полностью адаптивный хедер, который легко стилизовать.&#x20;

Ниже вы найдете готовые примеры анимированных иконок для вашего меню.

**CSS для "гамбургер" меню находится по следующему пути:**

_`📂 assets\css\src\navigation\hamburger-menu.css`_

<details>

<summary>CSS по-умолчанию (Опция 1 ниже)</summary>

```css
/*--------------------------------------------------------------
# Hamburger menu
--------------------------------------------------------------*/

/**
 * The markup can be adjusted in customize_mobile_menu_toggle() function
 * at the /inc/Nav_Menus/Component.php file.
 */

.hamburger {
	cursor: pointer;
	transition-duration: 500ms;
}

.hamburger .meat {
	display: block;
	height: 4px;
	width: 30px;
	margin: 6px 0;
	background-color: #222;
	transition-duration: 300ms;
}

.icon-nav.nav--toggled-on .hamburger {
	transform: translateX(12px);
}

.icon-nav.nav--toggled-on .hamburger .meat:nth-child(1) {
	transform: rotate(45deg) translateY(14px);
}

.icon-nav.nav--toggled-on .hamburger .meat:nth-child(2) {
	opacity: 0;
}

.icon-nav.nav--toggled-on .hamburger .meat:nth-child(3) {
	transform: rotate(-45deg) translateY(-14px);
}

```



</details>

**HTML для "гамбургер" меню находится по следующему пути:**

_`📂 inc\Nav_Menus\Component.php`_&#x20;

<details>

<summary>HTML-разметка по по-умолчанию (Опция 1 ниже)</summary>

```php
/**
 * Displays the primary navigation menu.
 *
 * @return string Mobile Nav Toggle HTML.
 */
public function customize_mobile_menu_toggle() {
	return '<button class="menu-toggle icon" aria-label="' . esc_html__( 'Open menu', 'wp-rig' ) . '" aria-controls="primary-menu" aria-expanded="false">
			div class="hamburger">
			<span class="meat"></span>
			<span class="meat"></span>
			<span class="meat"></span>
		</div>
	</button>';
}
```



</details>

## Готовые CodePen решения

Решения ниже уже готовы для использования с WP RIg Toolkit! Пользуйтесь на здоровье! :)

### Опция 1

{% embed url="https://codepen.io/skywardpro/pen/QWXbxqG" %}

### Опция 2

{% embed url="https://codepen.io/skywardpro/pen/JjQapxZ" %}
