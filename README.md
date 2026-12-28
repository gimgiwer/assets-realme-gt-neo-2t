# realme GT Neo 2T · RMX3357

[🇺🇸 English](README.md) | [🇷🇺 Русский](README.ru.md)

Eight editable SVG views of the realme GT Neo 2T and adapted system artwork for the ColorOS 17 F.20 port. The phone drawings use a transparent 219 × 467 canvas. The realme logo and camera lettering are paths, so you don't need to install fonts.

## Shaded models

<p align="center">
  <a href="models/realme-gt-neo-2t-back-black.svg"><img src="models/realme-gt-neo-2t-back-black.svg" alt="Black, back" width="22%"></a>
  <a href="models/realme-gt-neo-2t-front-black.svg"><img src="models/realme-gt-neo-2t-front-black.svg" alt="Black, front" width="22%"></a>
  <a href="models/realme-gt-neo-2t-back-white.svg"><img src="models/realme-gt-neo-2t-back-white.svg" alt="White, back" width="22%"></a>
  <a href="models/realme-gt-neo-2t-front-white.svg"><img src="models/realme-gt-neo-2t-front-white.svg" alt="White, front" width="22%"></a>
</p>

## Flat models

<p align="center">
  <a href="models/flat/realme-gt-neo-2t-back-black-flat.svg"><img src="models/flat/realme-gt-neo-2t-back-black-flat.svg" alt="Black, back" width="22%"></a>
  <a href="models/flat/realme-gt-neo-2t-front-black-flat.svg"><img src="models/flat/realme-gt-neo-2t-front-black-flat.svg" alt="Black, front" width="22%"></a>
  <a href="models/flat/realme-gt-neo-2t-back-white-flat.svg"><img src="models/flat/realme-gt-neo-2t-back-white-flat.svg" alt="White, back" width="22%"></a>
  <a href="models/flat/realme-gt-neo-2t-front-white-flat.svg"><img src="models/flat/realme-gt-neo-2t-front-white-flat.svg" alt="White, front" width="22%"></a>
</p>

## Fingerprint guides

![Fingerprint enrollment in both themes and screen protector removal](previews/fingerprint.gif)

| Guide | Resolution | Duration |
| --- | --- | --- |
| [Enrollment, light theme](fingerprint/finger_enroll_guide_optical_anim.mp4) | 2160 × 1080 | 1.5 s |
| [Enrollment, dark theme](fingerprint/finger_enroll_guide_optical_anim_dark.mp4) | 1920 × 1080 | 1.5 s |
| [Screen protector removal](fingerprint/finger_enroll_guide_remove_film.mp4) | 1920 × 1080 | 7 s |

The MP4 files store color on the left and an alpha mask on the right. The GIF shows the composited result at 20 fps. All three MP4 files use H.264 Main and yuv420p at 60 fps. The optical sensor sits at 91% of the display height.

## NFC

<p align="center">
  <a href="nfc/realme-gt-neo-2t-back-gray-coloros-17.svg"><img src="nfc/realme-gt-neo-2t-back-gray-coloros-17.svg" alt="NFC area" width="22%"></a>
  <a href="nfc/realme-gt-neo-2t-front-gray-coloros-17.svg"><img src="nfc/realme-gt-neo-2t-front-gray-coloros-17.svg" alt="Front" width="22%"></a>
</p>

The [Lottie animation](nfc/nfc_payment_animation.json) embeds its images. The [NFC folder](nfc/) includes 342 × 720 PNG and SVG files. Edit the [back with the NFC area](nfc/realme-gt-neo-2t-back-gray-coloros-17.svg) or the [front](nfc/realme-gt-neo-2t-front-gray-coloros-17.svg).

## Illustrations and overlays

| App | F.20 v9 resource | Files |
| --- | --- | --- |
| OShare | drawable/ios_intro_sample1 | [ka](illustrations/OShare/ka.webp) · [Gs, night](illustrations/OShare/Gs.webp) |
| MyDevices | drawable/function_iphone_2 | [yO, night](illustrations/MyDevices/yO.webp) |
| OPSynergy | drawable/iphone_share_card | [1D](illustrations/OPSynergy/1D.webp) · [PR, night](illustrations/OPSynergy/PR.webp) |
| Settings | raw/finger_enroll_guide_remove_film | [MP4](fingerprint/finger_enroll_guide_remove_film.mp4) |

The [four static overlays](overlays/src/) target OShare, MyDevices, OPSynergy and Settings in the F.20 v9 port. The [signed APKs](overlays/apk/) are intended for the system_ext/overlay directory of that build. The Settings overlay replaces only the screen protector guide. The two enrollment clips and NFC JSON are separate resources. Resource selection was checked with idmap2. The overlays have not been tested on a running phone. Run `sha256sum -c SHA256SUMS` from the repository root to verify the files.

## Credits and license

This independent project uses photos of the RMX3357 as references for the SVG drawings. The fingerprint guides adapt Settings animations. The NFC composition retains ColorOS layers. The WebP illustrations adapt artwork from OShare, MyDevices and OPSynergy. The previews and overlay packages also contain these materials.

You may copy, adapt and use gimgiwer’s original contributions in commercial products, including device firmware, under [CC BY 4.0](LICENSE). Third-party artwork and trademarks remain the property of their respective owners. [See the license scope](NOTICE.md#english).

### How to give credit

For firmware, you can put the following credit in the device’s Licenses or About screen. You do not need to display it over the animation.

> [realme GT Neo 2T artwork and animation adaptations](https://github.com/gimgiwer/assets-realme-gt-neo-2t) by gimgiwer · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

If you modified the material, indicate your changes and retain existing modification notices.

### Alternative licensing

To request different terms, including permission to use the artwork without attribution, contact [gimgiwer](https://github.com/gimgiwer). Separate agreements cover only the rights the author holds. Commercial use is already permitted under CC BY 4.0.
