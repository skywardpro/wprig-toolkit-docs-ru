# 🗃️ File System Structure

Compared to the default WP Rig, a significant portion of the file structure has been redesigned to provide a more flexible and convenient development environment.

On this page, we will provide an overview of the entire file structure of WP Rig, focusing only on the necessary folders and files. There may be more, but most of them are for production needs or are system files.

Here below you can take a wide look over folder structure.

:new: - Folder added in WPRig Toolkit

<table><thead><tr><th width="347">Folder</th><th>Purpose</th></tr></thead><tbody><tr><td>📂 /assets/</td><td></td></tr><tr><td>📂 /assets/css/src/</td><td><em>This is the folder for all CSS styles.</em></td></tr><tr><td>📂  /assets/css/src/framework/</td><td></td></tr><tr><td>📂  /assets/css/src/spacing-system/</td><td></td></tr><tr><td>📂  /assets/css/src/typography-system/</td><td></td></tr><tr><td>📂/assets/data/ <span data-gb-custom-inline data-tag="emoji" data-code="1f195">🆕</span></td><td>Эта папка используется для хранения файлов, которые не должны подвергаться изменениям, таких как <code>.json</code>, <code>.xml</code>, видео и анимированные <code>.svg</code> файлы, чтобы избежать риска их повреждения при минификации.</td></tr><tr><td>📂 /assets/fonts/ <span data-gb-custom-inline data-tag="emoji" data-code="1f195">🆕</span></td><td>Место для хранения ваших пользовательских файлов шрифтов, таких как <code>.woff</code>, <code>.woff2</code>, <code>.ttf</code>, <code>.eot</code> и других форматов веб-шрифтов.</td></tr><tr><td>📂 /assets/images/src/</td><td><em>This is the folder for all images.</em></td></tr><tr><td>📂 /assets/images/src/icons/ <span data-gb-custom-inline data-tag="emoji" data-code="1f195">🆕</span></td><td><em>Your icons which will be used for sprites generation. <strong>For now only SVG icons are used for SVG sprite generation.</strong></em></td></tr><tr><td>📂 /assets/js/</td><td><em>This is the folder for all JavaScript files.</em></td></tr><tr><td>📂 /config/</td><td><em>This folder contains WP Rig configuration files. Please watch an official video to learn more about how to configure WP Rig.</em></td></tr><tr><td>📂 /functions/</td><td><em>This is the place for storing parts of functions.php. For more information, see the</em> <a href="https://www.notion.so/Functions-php-38b8875675fe425f8158bfee271a2066?pvs=21"><em>Functions.php Guide</em></a><em>.</em></td></tr><tr><td>📂 /inc/</td><td><em>The folder contains all WP Rig components.</em> </td></tr><tr><td>📂  /inc/Toolkit_Components/ <span data-gb-custom-inline data-tag="emoji" data-code="1f195">🆕</span></td><td><em>This folder contains element-based components, which are responsible for creating or maintaining specific parts of your website, rather than site-wide features. For example, a lightbox plugin that is limited to images and galleries. For more information, please</em> <a href="https://www.notion.so/WP_Rig_Toolkit-84dea07cca79455c9fb8c8d13df59e2c?pvs=21"><em>read about Elements</em></a><em>.</em></td></tr><tr><td>📂 /languages/</td><td><em>Folder for language template (.pot file) and theme translation.</em></td></tr><tr><td>📂 /optional/</td><td><em>This folder contains optional .php files that you can use as templates.</em></td></tr></tbody></table>









📂 /vendor-override/

_Currently, these are just rules that override the default vendor style. In the future, there should be a solution for automatically overriding vendor files._

🎨 global.css📂 /vendor/

_All third-party CSS styles. Should not be modified by you._

📂 /data/📂 /src/

_This is the folder for all your data files like .json, .xml etc._

📍 We prefer to create subfolders for better organizing data files.🚧 Currently, there is no optimization method implemented for data files. The output files will be identical copies of the original sources.📂 /fonts/

_This is the folder for your custom fonts._ [_Why store fonts locally?_](https://www.notion.so/Fonts-e11b84115c064b4c88e70ea34798a66f?pvs=21)

📂 /images/

_This is the folder for all images and icons._



📂 /src/

_All of the image files that are inside will be combined and compressed for the production theme._

📂 /icons-svg/

_This is the place for all of your icons._

📂 /sprite/

_This is the place for all of your .svg icons, which will be combined and used to create_ [_SVG Sprite_](https://www.notion.so/SVG-Sprites-92ee5384a29d438da8618a810d9b0f63?pvs=21) _file._

📂 /js/

_This is the folder for all JavaScript files._

📂 /src/

_All of the JavaScript files that are inside will be combined and compressed for the production theme._

[global.js](https://www.notion.so/global-js-3d6bc7b3f96e47f192e285af0cd2ace0?pvs=21)

[elements-configuration.js](https://www.notion.so/elements-configuration-js-b0c2a6cbd0b94f47941d85f6be875a44?pvs=21)

📂 /vendor/

_All third-party JavaScript styles. Should not be modified by you._

📂 /template-parts/

_This folder contains partial .php files that are used in your templates and for large global sections such as the header and footer._

📂 /content/

_File parts for content output._

📂 /footer/

_File parts for the footer._

📂 /forms/

_This is the folder for your forms. Extremely useful if you are using 3rd party forms (static forms, CRM forms)._

📂 /header/

_File parts for the header._

📂 /sections/

_This is the folder for your custom sections and blocks._
