# 🎨 Система Типографики

Контент на сайте всегда структурируется с использованием заголовков разного уровня, параграфов и вспомогательных элементов. Иногда требуется стилизовать один элемент, как другой. Например, сделать заголовок `h2` визуально похожим на `h1` или задать тегу `span` размер шрифта, как у заголовка `h2`. Это особенно важно для поддержания правильной иерархии контента с точки зрения SEO.

Кроме того, важно обеспечить адаптивность всех элементов, сохраняя гибкость для дизайнера.

### Решение WP Rig Toolkit

WP Rig Toolkit предлагает элегантное и простое решение для управления типографикой, аналогичное системе отступов.

**Логика работы:**

**1) Создание размеров типографики:**

* Дизайнер создает набор размеров для вашей типографики (не забывая использовать принцип Typescale! :) ).
* Обычно это около 10-15 вариантов для заголовков, основного текста, лейблов и мелких элементов.

<figure><img src="../.gitbook/assets/image (6).png" alt="Размеры шрифтов в Figma." width="284"><figcaption><p>Выглядеть это может примерно вот так.</p></figcaption></figure>

**2) Переносим стили в WP Rig:**

* В файле `assets/css/src/typography_typography-system.scss` создается набор элементов:

```scss
// Custom Typography Styles
"typo--title": (font-size: 6rem, line-height: 1.05, letter-spacing: -1px),
"typo--h1": (font-size: 4.8rem, line-height: 1.12, letter-spacing: -1px),
// etc.
```

Дополнительно можно задать веса и стили шрифтов для больше  гибкости (**используем только реально используемые значения**):

```scss
// Font Style Classes
"typo--normal": (font-style: normal),
"typo--italic": (font-style: italic),

// Font Weight Classes
"typo--light": (font-weight: 300),
"typo--regular": (font-weight: 400),
"typo--medium": (font-weight: 500),
"typo--semibold": (font-weight: 600),
"typo--bold": (font-weight: 700),
"typo--extra-bold": (font-weight: 800),
"typo--black": (font-weight: 900),
```

* **Определение брейкпоинтов:**
  * По умолчанию используются брейкпоинты Bulma:

```scss
// Define breakpoints for responsive design, ensuring typography scales well on different devices.
$breakpoints: (
    xs: 0,
    tablet: 769px,
    desktop: 1024px,
    widescreen: 1216px,
    fullhd: 1408px,
) !default;
```

**3) Генерируем систему типографики:**

* Для генерации используйте команду:

```json
npm run build:typo
```

В результате создается файл `assets/css/src/typography_typography-system.css`, который при сборке темы становится частью `global.css`.

**5) Используем классы для стилизации с адаптивностью:**

* Пример стилизации элемента `span` под заголовок с поддержкой адаптивности:

```html
<span class="typo--h3 typo--h2__desktop typo--h1__fullhd">Some pseudotitle</span>
```

В этом примере элемент `span` отображается как `h3` по умолчанию, как `h2` на десктопах и как `h1` на экранах FullHD.



