# realme GT Neo 2T · RMX3357

[🇺🇸 English](README.md) | [🇷🇺 Русский](README.ru.md)

Восемь SVG-изображений realme GT Neo 2T и адаптированная графика для порта ColorOS 17 F.20. У всех моделей прозрачный холст 219 × 467. Логотип realme и надпись у камер нарисованы контурами.

## Модели с тенями

<p align="center">
  <a href="models/realme-gt-neo-2t-back-black.svg"><img src="models/realme-gt-neo-2t-back-black.svg" alt="Чёрный, вид сзади" width="22%"></a>
  <a href="models/realme-gt-neo-2t-front-black.svg"><img src="models/realme-gt-neo-2t-front-black.svg" alt="Чёрный, вид спереди" width="22%"></a>
  <a href="models/realme-gt-neo-2t-back-white.svg"><img src="models/realme-gt-neo-2t-back-white.svg" alt="Белый, вид сзади" width="22%"></a>
  <a href="models/realme-gt-neo-2t-front-white.svg"><img src="models/realme-gt-neo-2t-front-white.svg" alt="Белый, вид спереди" width="22%"></a>
</p>

## Плоские модели

<p align="center">
  <a href="models/flat/realme-gt-neo-2t-back-black-flat.svg"><img src="models/flat/realme-gt-neo-2t-back-black-flat.svg" alt="Чёрный, вид сзади" width="22%"></a>
  <a href="models/flat/realme-gt-neo-2t-front-black-flat.svg"><img src="models/flat/realme-gt-neo-2t-front-black-flat.svg" alt="Чёрный, вид спереди" width="22%"></a>
  <a href="models/flat/realme-gt-neo-2t-back-white-flat.svg"><img src="models/flat/realme-gt-neo-2t-back-white-flat.svg" alt="Белый, вид сзади" width="22%"></a>
  <a href="models/flat/realme-gt-neo-2t-front-white-flat.svg"><img src="models/flat/realme-gt-neo-2t-front-white-flat.svg" alt="Белый, вид спереди" width="22%"></a>
</p>

## Оптический сканер

![Регистрация в светлой и тёмной темах и снятие плёнки](previews/fingerprint.gif)

| Ролик | Размер | Длительность |
| --- | --- | --- |
| [Регистрация, светлая тема](fingerprint/finger_enroll_guide_optical_anim.mp4) | 2160 × 1080 | 1,5 с |
| [Регистрация, тёмная тема](fingerprint/finger_enroll_guide_optical_anim_dark.mp4) | 1920 × 1080 | 1,5 с |
| [Снятие плёнки](fingerprint/finger_enroll_guide_remove_film.mp4) | 1920 × 1080 | 7 с |

Центр сканера расположен на 91% высоты экрана от верхнего края. В MP4 слева записан цвет, справа — синхронная маска прозрачности. Белый цвет маски показывает непрозрачные участки. Все три файла используют H.264 Main, yuv420p и 60 кадров/с. В GIF маска уже применена, частота снижена до 20 кадров/с.

## NFC

<p align="center">
  <a href="nfc/realme-gt-neo-2t-back-gray-coloros-17.svg"><img src="nfc/realme-gt-neo-2t-back-gray-coloros-17.svg" alt="Зона NFC" width="22%"></a>
  <a href="nfc/realme-gt-neo-2t-front-gray-coloros-17.svg"><img src="nfc/realme-gt-neo-2t-front-gray-coloros-17.svg" alt="Вид спереди" width="22%"></a>
</p>

[Анимация Lottie](nfc/nfc_payment_animation.json) содержит встроенные изображения. В [папке NFC](nfc/) лежат отдельные SVG и PNG размером 342 × 720. Для редактирования доступны [задняя панель с зоной NFC](nfc/realme-gt-neo-2t-back-gray-coloros-17.svg) и [экран](nfc/realme-gt-neo-2t-front-gray-coloros-17.svg).

## Иллюстрации и оверлеи

| Приложение | Ресурс в F.20 v9 | Файлы |
| --- | --- | --- |
| OShare | drawable/ios_intro_sample1 | [ka](illustrations/OShare/ka.webp) · [Gs, ночь](illustrations/OShare/Gs.webp) |
| MyDevices | drawable/function_iphone_2 | [yO, ночь](illustrations/MyDevices/yO.webp) |
| OPSynergy | drawable/iphone_share_card | [1D](illustrations/OPSynergy/1D.webp) · [PR, ночь](illustrations/OPSynergy/PR.webp) |
| Settings | raw/finger_enroll_guide_remove_film | [MP4](fingerprint/finger_enroll_guide_remove_film.mp4) |

[Исходники RRO](overlays/src/) · [Подписанные RRO](overlays/apk/)

Четыре статических оверлея рассчитаны на system_ext/overlay в порте F.20 v9. Оверлей Settings меняет только гайд снятия плёнки. Оба ролика регистрации и NFC JSON поставляются отдельно. Выбор ресурсов проверен через idmap2. Работа на телефоне после установки не проверялась.

Целостность файлов можно проверить из корня папки командой `sha256sum -c SHA256SUMS`.

## Происхождение и лицензия

Это независимый проект. Векторные модели нарисованы по фотографиям RMX3357. Ролики адаптированы из Settings, а NFC-анимация сохраняет часть исходных слоёв ColorOS. Для изображений WebP использована графика OShare, MyDevices и OPSynergy. Эти материалы также входят в превью и оверлеи.

Собственные работы gimgiwer доступны по лицензии [CC BY 4.0](LICENSE). Их можно копировать, изменять и включать в коммерческие продукты, в том числе в прошивки. Права на сторонние материалы и товарные знаки остаются у их владельцев. [Какие материалы охватывает лицензия](NOTICE.md#русский).

### Как указать авторство

В прошивке можно разместить такую запись в разделе «Лицензии» или «Об устройстве». Показывать её поверх анимации не требуется.

> [Графика и адаптация анимаций для realme GT Neo 2T](https://github.com/gimgiwer/assets-realme-gt-neo-2t) — gimgiwer · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Если вы меняли материалы, отметьте изменения и сохраните сведения о предыдущих доработках.

### Альтернативное лицензирование

Если вам нужны другие условия, в том числе разрешение на использование графики без указания авторства, свяжитесь с [gimgiwer](https://github.com/gimgiwer). Отдельное соглашение может охватывать только те права, которые принадлежат автору. CC BY 4.0 уже разрешает коммерческое использование.
