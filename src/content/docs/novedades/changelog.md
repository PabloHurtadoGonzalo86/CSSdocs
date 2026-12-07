---
title: Changelog automático de CSS
description: Página que se actualiza automáticamente cada semana con cambios reales detectados en CSS a través de MDN Web Docs, CSSWG Drafts y caniuse.
---

Esta página se actualiza automáticamente cada semana mediante el workflow
[`weekly-css-watch.yml`](https://github.com/PabloHurtadoGonzalo86/CSSdocs/blob/main/.github/workflows/weekly-css-watch.yml).

Cada entrada enlaza cambios **reales** detectados en tres fuentes oficiales — nunca contenido inventado:

- **MDN Web Docs** (`mdn/content`): commits recientes que tocan la referencia de CSS.
- **CSSWG Drafts** (`w3c/csswg-drafts`): commits recientes en las especificaciones en desarrollo.
- **caniuse**: cambios de madurez (`status`) en un listado vigilado de características modernas de CSS.

Cuando aparece una entrada relevante aquí, es una señal de que alguna página de esta
documentación podría necesitar una revisión manual.

---

*Todavía no se ha ejecutado ninguna vigilancia semanal. La primera ejecución programada
sentará la base de comparación (ver `.github/scripts/state.json`).*

---

# Vigilancia semanal de CSS — 2026-07-10

Primera ejecucion: se ha guardado el estado inicial (commits de referencia y estados de madurez de caniuse). A partir de la proxima ejecucion semanal se compararan los cambios reales frente a este punto de partida.

---

# Vigilancia semanal de CSS — 2026-07-10

## MDN Web Docs — cambios en la referencia de CSS
- [Fix minor typos across several pages (#44674)](https://github.com/mdn/content/commit/7f138099644a02640a903b2abc39e685ca8ca7cd) (2026-07-09)
- [Remove 'border' from list of properties that can be given a 'url()' (#44671)](https://github.com/mdn/content/commit/039b9d3f05cae775b88d4bdb09c533af62246e32) (2026-07-09)
- [chore(dict): fix typos (#44653)](https://github.com/mdn/content/commit/afcdfa050626bb7eb05ee693df8997020db9ff2e) (2026-07-08)
- [add `Snap a length as a line width` (#44194)](https://github.com/mdn/content/commit/b25b4a98b757fbd05ce1fb74b1b78f3fcf917729) (2026-07-08)
- [CSS overflow property description (#44340)](https://github.com/mdn/content/commit/ef6043b9d32b240262f6a29b719c02a7f61a5066) (2026-07-08)
- [Synchronize with BCD v8.0.5 (#44639)](https://github.com/mdn/content/commit/513146a616213fee548fdcf72dc1359030eb3395) (2026-07-04)
- [New pages: *-rule-visibility-items (#44616)](https://github.com/mdn/content/commit/34838ae7d32e78bfe01dbf2c266257ef0f8305c4) (2026-07-03)
- [ci(deps-dev): bump prettier from 3.8.5 to 3.9.4 (#44606)](https://github.com/mdn/content/commit/8d9cda4e9080e9c324a521f40c7e0704ef94ce07) (2026-07-03)
- [Update fit-content() documentation for clarity (#44602)](https://github.com/mdn/content/commit/5e4520f9cd84f65d470ec57efef7a73bbe9fd686) (2026-07-03)
- [fix: auto-cleanup by bot (#44623)](https://github.com/mdn/content/commit/fb0c5c4bd92cfdc043afcfca944c658cbf592b34) (2026-07-02)
- [Document CSS `alpha()` function (#44506)](https://github.com/mdn/content/commit/1055ee79c55c33ef82e2efc27ed248a561365724) (2026-07-01)
- [fix(css): correct attr() restriction in url-taking functions (#44589)](https://github.com/mdn/content/commit/3e21789c23062f7cfffa6fd7e24bd9dfc2c38551) (2026-06-29)
- [border-image shorthand reset info (#44560)](https://github.com/mdn/content/commit/0cf00ab40deebad90225815e1881ae89bbca085b) (2026-06-23)
- [Update the description for an `image-rendering` example (#44558)](https://github.com/mdn/content/commit/d314d089e9be9ac78a91ba95ee80cad7d3cbe8c2) (2026-06-23)
- [Add `display-p3-linear` to predefined color spaces (#44496)](https://github.com/mdn/content/commit/99251a2a7cc534462d5c0ad6fbcb17905e4df826) (2026-06-23)
- [untangle `border/column-rule/outline-width` from `*-style` properties value (#44195)](https://github.com/mdn/content/commit/a06cf3dca37bb7da1d5e5ad98c5d15a10dde3e8c) (2026-06-22)
- [Fix underlying translateX value typo in `animation-composition` (#44521)](https://github.com/mdn/content/commit/68bff8f2a51944e80394307c8e5c2879c167b126) (2026-06-21)
- [Fix CSS Flex documentation on behavior of `start` with reversed `flex-direction` (#44508)](https://github.com/mdn/content/commit/170d71538522a7dc3d98e8f5c5ba0f22c47d6c7f) (2026-06-21)
- [Synchronize with BCD v8.0.4 (#44523)](https://github.com/mdn/content/commit/361dd9caf4ac5db8a73cc33e4d8ee43fa2e35fcc) (2026-06-19)
- [Editorial review: Document element-scoped view transitions (#44217)](https://github.com/mdn/content/commit/3114d1b72a4d46d314caa7f73f775a1f6f7407dc) (2026-06-19)
- [New module: CSS gaps (#44447)](https://github.com/mdn/content/commit/53745a2089268ce62bf79695d7d347bcbd0abe57) (2026-06-18)
- [Update CSS background-color (#44336)](https://github.com/mdn/content/commit/21fddb9643fae34dce16aec8eb5dd86cc29e0b7c) (2026-06-18)
- [CSS `font` semi-shorthand property (#44387)](https://github.com/mdn/content/commit/efad19be74655f7a9c78f78d81cd4fb18d551033) (2026-06-18)
- [timeline-range-name defaults (#44353)](https://github.com/mdn/content/commit/ddd76a60b6f33cf077f9fdc5d1377ff94acd5aa4) (2026-06-17)
- [Improve clarity of `animation-composition` (#44431)](https://github.com/mdn/content/commit/682dfd30caf9790bcc9b90ad90ce951373bc86af) (2026-06-17)

## CSSWG Drafts — cambios en especificaciones
- [[meta] Don't scrub raw HTML from markdown. (#14166)](https://github.com/w3c/csswg-drafts/commit/57a1abdbb57aea5e1f70b06e8fa229427011ec00) (2026-07-10)
- [[css-image-animations] Manual anchors](https://github.com/w3c/csswg-drafts/commit/ea1b6104ba265dae7b9aba95c801adf13561fd57) (2026-07-10)
- [[css-image-animation] and ids to section titles](https://github.com/w3c/csswg-drafts/commit/f33b2e36fe44c776b4eb3b34861b043e951f878f) (2026-07-10)
- [[css-color-4][editorial] fix warning about variable only used once](https://github.com/w3c/csswg-drafts/commit/94c46c67c6832f7c506d70f007b68d5a4e77406b) (2026-07-09)
- [[css-color-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/f37938a30d65f0a8ff8da7930322c55da03dbff0) (2026-07-09)
- [[css-color-4] Clarify carry-forward in color interpolation #14134](https://github.com/w3c/csswg-drafts/commit/526bc74aef4192ff1a4b3f8f3f782b836b6ef87c) (2026-07-09)
- [[css-link-params][editorial] Prepare for FPWD](https://github.com/w3c/csswg-drafts/commit/c7d565cd958ae69e264839f4a4d750d8db3e3ad5) (2026-07-03)
- [[css-view-tranitions-2] Update two-phase view transition explainer (#14145)](https://github.com/w3c/csswg-drafts/commit/6106271c16dbb9d90e8fe1ae9fdbdd4d4d8a3378) (2026-07-08)
- [[css-navigation-1] Remove controversial parts (#14138)](https://github.com/w3c/csswg-drafts/commit/98f7294797021f48fb578fe59e9c73e12f7cdea6) (2026-07-07)
- [[css-speech-1][editorial] Enforce positive <generic-voice> variant using range notation (#14124)](https://github.com/w3c/csswg-drafts/commit/b99f0c7aabea5d3d559991aad43d3eb1866c8b6a) (2026-07-02)
- [[selectors-4][editorial] Update previous versions](https://github.com/w3c/csswg-drafts/commit/a3a7543a98003f4c218cb9e5d284ede7393d1c00) (2026-07-02)
- [[selectors-4][editorial] silence bikeshed nitpicking](https://github.com/w3c/csswg-drafts/commit/7780a1fef5eedbc2f7e32be64f071068d1dfb618) (2026-07-02)
- [[selectors-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/aa61b2cffedd74f649515d35ab457594d7446318) (2026-07-02)
- [[selectors-4] Better description of :lang() psuedo class selector #3022.](https://github.com/w3c/csswg-drafts/commit/1ed57ea00a366c70d7f018603c4f508f67fa4fd9) (2026-07-02)
- [[css-navigation-1] Change `:trigger-link` to `:nav-source` and include submit/form (#14122)](https://github.com/w3c/csswg-drafts/commit/d554423cee00e645b8bed6c8a963094deab649f0) (2026-07-01)
- [Clarify note on ViewTransition/types manipulation. (#14110)](https://github.com/w3c/csswg-drafts/commit/14685cd7383d9a2b49d075d76c5187f6ea571aac) (2026-07-01)
- [[selectors-4] Add CanIUse panels #1193 (#14120)](https://github.com/w3c/csswg-drafts/commit/387bbced5058e37ac273c6a840dddd255bef2839) (2026-07-01)
- [[css-navigation-1] Move parameter resolution into <<route-location>> instead of `:active-navigation` (#14119)](https://github.com/w3c/csswg-drafts/commit/0aa3d4092f277e50936d17490e15b9b414f08baf) (2026-07-01)
- [Initial plan](https://github.com/w3c/csswg-drafts/commit/1df9846dc2d3d8408b6cd22111964bc17d47f25f) (2026-03-20)
- [[cssom-view-1] Per flackr feedback, not worth making quirks mode care about single-axis.](https://github.com/w3c/csswg-drafts/commit/169b4342e2a46470236aed058e829efae61692ac) (2026-06-30)
- [[css-overscroll-1] Clarify the wording to be about scrollable axis.](https://github.com/w3c/csswg-drafts/commit/d5541f207f8c7ad2f345d59b0b36b9fcdf395f4f) (2026-06-30)
- [[css-conditional-5] Clarify a little bit that we can skip containers.](https://github.com/w3c/csswg-drafts/commit/416c9715a3c063d6c9705b4e3c96e966299bdda5) (2026-06-30)
- [[css-overscroll-1] Never mind, exclude single-axis scrollers from the scroll chain in their non-scrolling axis.](https://github.com/w3c/csswg-drafts/commit/23ba67b1be61d6f455a9cf46a2732df72e1aa68a) (2026-05-14)
- [[css-nav-1] Fix up 'can be manually scrolled' to care about axises, use it in a few more places.](https://github.com/w3c/csswg-drafts/commit/8f211ee559ce6ee64d2268e94cadccabf6425610) (2026-05-14)
- [[css-nav-1] Clean up some of the bikeshed errors](https://github.com/w3c/csswg-drafts/commit/f74689996f25df8092e2c3767fa186e12e9fa399) (2026-05-14)

---

# Vigilancia semanal de CSS — 2026-07-10

No se han detectado cambios relevantes esta semana en las fuentes vigiladas.

---

# Vigilancia semanal de CSS — 2026-07-13

## MDN Web Docs — cambios en la referencia de CSS
- [added missing word (#44698)](https://github.com/mdn/content/commit/a0b748b391f3ed7e6ef38e8eda3ecaa9efced926) (2026-07-13)

---

# Vigilancia semanal de CSS — 2026-07-20

## MDN Web Docs — cambios en la referencia de CSS
- [New pages: row-rule, *-style, and *-width (#44725)](https://github.com/mdn/content/commit/b13ef1ff1d0914617689df9074b24d41486e91b2) (2026-07-18)
- [Synchronize with BCD v8.0.7 (#44771)](https://github.com/mdn/content/commit/9cf3002bd29376c15d49df6fab2e6a264285abf6) (2026-07-18)
- [New CSS module page: `will-change` (#44210)](https://github.com/mdn/content/commit/5362c0545d8dc2a859fd2f64de41d576931d6a2e) (2026-07-18)
- [Fix scan media feature example: use interlace not interlaced (#44779)](https://github.com/mdn/content/commit/5a41c90092765ffe35958f439c2ab626714db340) (2026-07-18)
- [Change nonnegative to non-negative (#44765)](https://github.com/mdn/content/commit/0c62b082755017d0773ecaaee7e74efd5e066d0b) (2026-07-17)
- [Editorial review: Document responsive iframe sizing (#44598)](https://github.com/mdn/content/commit/04c41175b160dc00b1a1b8e4e13b2183d89fdf1a) (2026-07-17)
- [fix: auto-cleanup by bot (#44756)](https://github.com/mdn/content/commit/78291b4caa8c466d5e96480b7c0646f5f255952c) (2026-07-17)
- [fix: add note about relative URL resolution in custom properties for url() (#44751)](https://github.com/mdn/content/commit/b36b3e9dc1c4a60a4a382e57f1d3793164e2ca3f) (2026-07-16)
- [fix: soften 'never' to 'generally not' for pointer-events:none description (#44749)](https://github.com/mdn/content/commit/54363b174e87f0d2af789266d78eda0e9934bdbd) (2026-07-16)
- [Update muted HTML attribute description and examples (#44724)](https://github.com/mdn/content/commit/d1aa0dbd7441564e6ce8f6706c2022a2e1912d8c) (2026-07-16)
- [Editorial review: Document border-shape (#44191)](https://github.com/mdn/content/commit/cd0970bc03cf30a9a8089954cc542a17dbe9eba3) (2026-07-16)
- [fix: remove deprecated overflow:overlay from demo code (#44737)](https://github.com/mdn/content/commit/bd1e1e4c5979dc7b79f75dfcc787e5bff9510aef) (2026-07-16)
- [ci(deps-dev): bump prettier from 3.9.4 to 3.9.5 (#44676)](https://github.com/mdn/content/commit/4761340e600daad008747fb9aa48e28748a78422) (2026-07-15)
- [Fix simple code example oversight (#44717)](https://github.com/mdn/content/commit/7dbcde5a0aa6855447d015d99eba6fb8be6c2185) (2026-07-15)
- [New property: row-rule-color (#44549)](https://github.com/mdn/content/commit/c2b19ba089e2aa91491254bb76b9cbfcc27d7826) (2026-07-15)
- [Fix typo in Multicolumn Layout - Handling Overflow guide (#44692)](https://github.com/mdn/content/commit/fe28ff18c21cdea9ab159bafb972cc3f1e17cae7) (2026-07-13)

## CSSWG Drafts — cambios en especificaciones
- [[css-values-5] Editorial reorg of calc-size()](https://github.com/w3c/csswg-drafts/commit/c7573530343759ace8e46438a1fa2c44515b5554) (2026-07-17)
- [[css-values-5] Add WPT links](https://github.com/w3c/csswg-drafts/commit/df2c8d991cdad3582adb549bae076d7a05104ced) (2026-07-17)
- [[css-color-4] Avoid referencing "prepare for conversion", just state directly #14049](https://github.com/w3c/csswg-drafts/commit/226658f3d76cf165495b8faa92e8dfe60f7d7ae6) (2026-07-17)
- [[css-animations-2] Added `animation-delay-start`/`end` and made `animation-delay` a shorthand (#14167)](https://github.com/w3c/csswg-drafts/commit/dadb67bc264b412ff5f87cf6917912d4ae8a9c81) (2026-07-17)
- [[css-color-4] Clarified that the computed value of a deprecated system color is the color of the corresponding (non-deprecated) system color #13459](https://github.com/w3c/csswg-drafts/commit/e5e48fd957106f1f62fec295df5843583991aae3) (2026-07-16)
- [[web-animations-2] [scroll-animations] should calling play() reset the start time of a scroll-driven animation? (#14146)](https://github.com/w3c/csswg-drafts/commit/fea54cd6aa87f81e9ff7ea365366854eca28a284) (2026-07-16)
- [cleanup](https://github.com/w3c/csswg-drafts/commit/324e9d7e0fb1477bc7584d21c6862c00b1b742ae) (2026-07-15)
- [[css-color-4] Consolidated the resolution of system colors and deprecated system colors #13450](https://github.com/w3c/csswg-drafts/commit/ccbeef7edc7c0fd155a79040ec7bdc1265a4e723) (2026-07-15)
- [[css-color-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/f91ef82ca03a91ad3c9a66a116d06405a64747c2) (2026-07-15)
- [[css-color-4][editorial] Added gradients to the hue interpolation examples to make them clearer](https://github.com/w3c/csswg-drafts/commit/7ee4e3759bd56d191668a53287c8baa4cce9247b) (2026-07-15)
- [[css-mixins-1][editorial] Update WPT paths and add missing WPTs](https://github.com/w3c/csswg-drafts/commit/0da42c8afd3a2a237be8fcfe1831b40d0d35aca4) (2026-07-14)
- [[css-values-5] Make it a little clearer that attr() matches *identically* to attribute selectors.](https://github.com/w3c/csswg-drafts/commit/c48d1b1353552913cf1c534c4d4e01f1bc3bed21) (2026-07-13)
- [[selectors-4] Fix explanation of HTML's case-matching rules. Define the default matching of document-supplied strings. #2259](https://github.com/w3c/csswg-drafts/commit/a2e88f36185c396d795f0718594c3022ea911a0d) (2026-07-13)
- [[mediaqueries-4] Remove trailing mention for speech as not deprecated. Fix #6029](https://github.com/w3c/csswg-drafts/commit/ac212bb8b373768ccf3c583bf76e0c74d35bcd50) (2026-07-14)
- [[css-values-5][editorial] fix bikeshed issues](https://github.com/w3c/csswg-drafts/commit/0222af95924db44c8e10d993b614596cd6f35cbb) (2026-07-13)
- [[web-animations-2] Auto-aligning the start time should apply a pending playback rate (#14175)](https://github.com/w3c/csswg-drafts/commit/04c3840a291d62b095845786bbfbf05f1cd421f7) (2026-07-13)
- [Tweak prose to account for ident-token](https://github.com/w3c/csswg-drafts/commit/e82303fde06dcff89f8e8e004f161ccb78d2a577) (2026-07-13)
- [function-token includes the opening (](https://github.com/w3c/csswg-drafts/commit/1c83f3a46a6cf6c6be4d71234065cd6e15108cea) (2026-07-09)
- [Add changes entry](https://github.com/w3c/csswg-drafts/commit/9f912ea85e0fdacb8ad94d82a59672fcea579e33) (2026-07-09)
- [[css-mixins-1] Make parentheses optional for mixins without parameters. #13015](https://github.com/w3c/csswg-drafts/commit/e3b81f011c571887ccc2ad850e581174cd93641a) (2026-07-09)
- [replace `contain: view-transition` with `view-transition-scope: all` (#14171)](https://github.com/w3c/csswg-drafts/commit/6ebe5ca638a909b79cc8928aae0196ef1e96d050) (2026-07-13)

---

# Vigilancia semanal de CSS — 2026-07-27

## MDN Web Docs — cambios en la referencia de CSS
- [Update CSS function references (#44865)](https://github.com/mdn/content/commit/d1745aaf15baa2b3d48f67a51eba881a9f4f2c33) (2026-07-26)
- [CSS properties:  intro sentence in values section (#44873)](https://github.com/mdn/content/commit/071fd0613b1b5728d2d83845ea11512cb615067a) (2026-07-26)
- [Synchronize with BCD v8.0.8 (#44914)](https://github.com/mdn/content/commit/a9dc3374034d357cbfea717fd5d641605359e3c7) (2026-07-25)
- [link parameters property & param() function (#44852)](https://github.com/mdn/content/commit/35cd8b781219157e42b289364754cff862c2dd1a) (2026-07-24)
- [CSS property: value section intro (#44867)](https://github.com/mdn/content/commit/d4dc9d899ebec0e9c22a5bb9229f39f33457d8df) (2026-07-24)
- [New data type page: line-width (#44597)](https://github.com/mdn/content/commit/e9c03ba87f9ff4123150d8f7dc457bd546bdab83) (2026-07-24)
- [CSS `repeat()` function: page rewrite (#44601)](https://github.com/mdn/content/commit/01b76b3a2afa161bd2481e3623d76f05de4b2797) (2026-07-24)
- [FF153 CSS basic shape closest-/farthest-corner (#44827)](https://github.com/mdn/content/commit/1e7ba7f0645705dcd46dd7392f09284129cf87bf) (2026-07-24)
- [Fix typo in `font-weight` at-rule descriptor reference (#44888)](https://github.com/mdn/content/commit/c66cecb0ec58ddea1bd624aa89dd355d9b90b5c3) (2026-07-24)
- [Editorial review: Document the path-length CSS property (#44563)](https://github.com/mdn/content/commit/28f2781de2dbb8e81be94c87ff81fd0442cb4736) (2026-07-24)
- [fix(css): clarify ruby-position inter-character value (#44874)](https://github.com/mdn/content/commit/a52a9cd2b661e6e51e4b600c848207140265d362) (2026-07-23)
- [columns property: add value to interactive example (#44890)](https://github.com/mdn/content/commit/ab90c79ca764c4431c7f4a078d81c02ef4bfce2e) (2026-07-23)
- [Page updates: column-rule-* (#44755)](https://github.com/mdn/content/commit/5cf8432d980cbe9b7e5611d647d8566b5c4ff3ed) (2026-07-21)
- [CSS value intro sentence position (#44833)](https://github.com/mdn/content/commit/c0c85c3dc0d6ff4247c85b0144149e584d74b625) (2026-07-21)

## CSSWG Drafts — cambios en especificaciones
- [[css-values-4][editorial] Slightly reword the automatic clamping text to make it clearer that it's often implicit/UA-defined.](https://github.com/w3c/csswg-drafts/commit/5849ec370c7edc65dcade47d25e113d8798d33b8) (2026-07-23)
- [[css-values-5][editorial] Fix markup](https://github.com/w3c/csswg-drafts/commit/6200ae897402813de98f750ca5dc80eb43cb5533) (2026-07-23)
- [[css-values-5] Specify that normal simplification *is* done on the calculation (and basis if needed), same as math functions.](https://github.com/w3c/csswg-drafts/commit/55f964529ec847328c9253ceaae1798a9f3412d4) (2026-07-23)
- [[filter-effects-1] Removed SVGURIInterface from SVGFilterElement. #13949](https://github.com/w3c/csswg-drafts/commit/65f6c90e61e89ea7c14c1196390f714d9f39b6f4) (2026-07-22)
- [[selectors-4][editorial] correct link to html a element not lab (color) a](https://github.com/w3c/csswg-drafts/commit/08f2f799da6a306e8bf5daca208683717f26d643) (2026-07-22)
- [[selectors-4][editorial] Mark some sections explicitly as non-normative, in hopes the normative reference checker is helped](https://github.com/w3c/csswg-drafts/commit/5606680f8d8141c39fd07d99331a6fea94c1293b) (2026-07-22)
- [[selectors-4][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/0319971bd0fada94b50b5f79d3ce95589c757e3e) (2026-07-22)
- [[selectors-4] Changed HTML5 references to HTML LS](https://github.com/w3c/csswg-drafts/commit/45dbb1507f09ceb9cceca5a7ab70ed33a8c74851) (2026-07-22)
- [[selectors-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/c2f4c82b646edb4c6467354dd7e740c05d505b4f) (2026-07-22)
- [[selectors-4][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/71f240e7a761c4c0969641e9f2392c916132b8d6) (2026-07-22)
- [[css-sizing-5][editorial] Add/tweak notes in interpolation-size.](https://github.com/w3c/csswg-drafts/commit/5c21b073ea303b1331f82921ce6137336b6f102d) (2026-07-20)
- [[css-values-5][editorial] Fix example code to current syntax/rules.](https://github.com/w3c/csswg-drafts/commit/66a5b4b80962d51e44e03e8d07ed62a13c4b785f) (2026-07-20)
- [[css-values-5] Revert previous edit about simplification at specified/computed time, it's just an interpolation operation.](https://github.com/w3c/csswg-drafts/commit/63bd6aec4bb234baf896bd3307aef1753923f01f) (2026-07-20)
- [[css-values-5][editorial] Shift 'simplifying calc-size()' back to being under 'interpolating', as it only concerns interpolation.](https://github.com/w3c/csswg-drafts/commit/762e5ca4b20b0ae4cb44ca0d8a569525ee2cc13f) (2026-07-20)
- [[css-values-5][editorial] Define all the calc-basis values more explicitly in our normal list fashion; slightly rearrange surrounding text to fit.](https://github.com/w3c/csswg-drafts/commit/8c67ba03f553e5697424ac13a5d3f3188bc82bf2) (2026-07-20)
- [[css-font-loading] Add support for the new  terminology and alias the old (#14197)](https://github.com/w3c/csswg-drafts/commit/11aef64584da64cd350bd221fc598adf6ec40894) (2026-07-20)
- [[css-color-4] Changed the previous term "Required conversion" to "Conversion, if required" because the former term was misleading #14204](https://github.com/w3c/csswg-drafts/commit/553385de6177e28f6c9cbccb480caee0cdd724c9) (2026-07-20)

---

# Vigilancia semanal de CSS — 2026-08-03

## MDN Web Docs — cambios en la referencia de CSS
- [THank! docs(css): remove stale flex-basis 0% vs 0 warning on `flex` page (#44963)](https://github.com/mdn/content/commit/28839be2d5cdb1235fdd75b873c90cf491e93367) (2026-07-31)
- [Mark all legacy SVG1 writing-mode values as deprecated (#44974)](https://github.com/mdn/content/commit/52b551c479b9ab85215a05e40161013e3f285746) (2026-07-31)
- [Note the SVG rotate() center-of-rotation syntax (#44979)](https://github.com/mdn/content/commit/80ab11f9d757b49325122071a8a6210440ec6551) (2026-07-31)
- [New CSS property: rule (#44947)](https://github.com/mdn/content/commit/f4d39e4f5a6f426bff5f91cccb5b6fadff094e27) (2026-07-30)
- [CSS minor fix: added missing "flexbox" (#44955)](https://github.com/mdn/content/commit/b5c3edee358451f960799810aaed0749e5f1b2be) (2026-07-30)
- [Fix broken links, HTTP→HTTPS upgrades, and article/typo corrections (#44733)](https://github.com/mdn/content/commit/7ed7b730bf88307cc6cf34b82bb1d735b9a1aa1f) (2026-07-28)
- [fix: missing apostrophe in CSS Replaced Elements guide ('dont' -> 'don't') (#44928)](https://github.com/mdn/content/commit/7b47c1b23681675bdaaa3788d1c177ac92eb925f) (2026-07-27)

## CSSWG Drafts — cambios en especificaciones
- [[web-animations-css-integration] Drop Web Animations CSS Integration spec](https://github.com/w3c/csswg-drafts/commit/e1f921c97d8e50fb54d087f81a16b91f5d33a34f) (2026-08-03)
- [[css-backgrounds-4][editorial] Sort background-origin and background-clip values in canonical order (#14257)](https://github.com/w3c/csswg-drafts/commit/bbbe9a687b92585ad2587e2441e439e838d99fec) (2026-08-03)
- [[css-gaps-1] Update Privacy Considerations per wide review feedback.](https://github.com/w3c/csswg-drafts/commit/13b14ec48af0219c893713d670cf80d8c014a648) (2026-07-31)
- [typo](https://github.com/w3c/csswg-drafts/commit/e595770f2216380e954462fab5b54222b6c066bf) (2026-07-31)
- [[css-color-5][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/34d6bf9698913d418d24dd0e29fc674a53830b7e) (2026-07-31)
- [[css-color-5][editorial] Add examples of RCD alpha() serialization, #13994](https://github.com/w3c/csswg-drafts/commit/55eb4e60ace2723c82caf2d888e09b9f3ecd512b) (2026-07-31)
- [[css-navigation-1][editorial] Update title (#14242)](https://github.com/w3c/csswg-drafts/commit/dbb54ef0c224308747560a9c6021eb0714b98c37) (2026-07-30)
- [[selectors-4][editorial] Make non-normative references more clearly marked so the normative references checker doesn't trip over them so much](https://github.com/w3c/csswg-drafts/commit/c282dbebe51162f438dcafa1a1d77634f366a6e3) (2026-07-30)
- [[css-syntax-3][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/f971255463f01fb740e2a3a7ecfe83e319cddab9) (2026-07-30)
- [better layout](https://github.com/w3c/csswg-drafts/commit/d5c592fdb6102834457b1284714b2b0f62ea9c87) (2026-07-28)
- [[css-color-hdr][editorial] Add JzCzhz prim-sec diagram to the JzCzhz section](https://github.com/w3c/csswg-drafts/commit/df2044c097c6c7769652cf289f3a7be07810fcd8) (2026-07-28)
- [[css-color-hdr][editorial] Add Jzazbz prim-sec diagram and its generator script](https://github.com/w3c/csswg-drafts/commit/7b804b8ffc2e3481a2eab7d22b25d21d25f0989b) (2026-07-28)
- [[css-color-4][editorial] Add generator script for Oklch prim-sec diagrams](https://github.com/w3c/csswg-drafts/commit/178bea27ffcffd0ef418a5c6f4184bb41b7da168) (2026-07-28)
- [[css-color-4][editorial] Add Oklab a,b plane diagrams for predefined RGB color spaces](https://github.com/w3c/csswg-drafts/commit/133fcc7e84c534a382d94519ee910840e003bd8a) (2026-07-28)
- [Remove a dangling scroll completion para from CSSOM View 1](https://github.com/w3c/csswg-drafts/commit/dc3101a1c758940d05a650bafd1cbc6e0865fabb) (2026-07-27)
- [[css-color-4][editorial] Add note to hwb about Abney effect](https://github.com/w3c/csswg-drafts/commit/4dbb2edad06e2ebc0cb47aa39d019c5fd5e0cc3f) (2026-07-24)
- [[web-animations-1] Specify handling of duration string values other than auto](https://github.com/w3c/csswg-drafts/commit/9fc6f40a056ea714a35acb9414a73f92edc8ce53) (2026-07-28)

---

# Vigilancia semanal de CSS — 2026-08-10

## MDN Web Docs — cambios en la referencia de CSS
- [Revise flex-direction property (#44956)](https://github.com/mdn/content/commit/c965bd5938085b2dab7d19734adbe3db0914ba5d) (2026-08-07)
- [[CSS] Add grid-lanes documentation to display property (#44436)](https://github.com/mdn/content/commit/24cdca6f7927df0c49c00d272f68d4a25c817af3) (2026-08-07)
- [Synchronize with BCD v8.0.10 (#45039)](https://github.com/mdn/content/commit/343ab51426f9279175b8f71fff911621d0a7da20) (2026-08-07)
- [Fix typos: withing -> within, wll -> will, bellow -> below (#45040)](https://github.com/mdn/content/commit/f49f1d49a7ea045dd1365834d8931721894c1aaf) (2026-08-07)
- [fix: resolve weekly spelling check findings (#44906)](https://github.com/mdn/content/commit/c655f38c10ba17b853b0e66b43cf4cf2b176e424) (2026-08-04)
- [Fix weekly spelling check (#44962)](https://github.com/mdn/content/commit/4b837c21d9138c61a81ac584cd4319cf22d1388c) (2026-08-04)
- [New pages: rule-* shorthand properties (#44895)](https://github.com/mdn/content/commit/e08f8e5467c3af416ca82f00bfbf19d718d6fbab) (2026-08-04)
- [Synchronize with BCD v8.0.9 (#45000)](https://github.com/mdn/content/commit/e57e3fdd4ab6fb372ddc3d78e5b428f318202426) (2026-08-04)
- [Remove outdated browser compatibility info about sideways-rl and sideways-lr (#44970)](https://github.com/mdn/content/commit/08c6d21d1e741aa3d96296edaa4964ebfcdbaded) (2026-08-03)

## CSSWG Drafts — cambios en especificaciones
- [[css-egg-1] Added random units](https://github.com/w3c/csswg-drafts/commit/f86e27657b041700249811a974f7c4a80df20d82) (2026-08-07)
- [[web-animations-1][web-animations-2] Simplify auto fill mode calculation in level 1](https://github.com/w3c/csswg-drafts/commit/914ce4bbc2b25bb3c7b50b7b844a5f1a164b6ed6) (2026-08-07)
- [Add links from drafts homepage to explainers](https://github.com/w3c/csswg-drafts/commit/6af23215645075e9e88751765ea07d0d1231c5d6) (2026-07-31)
- [Fix link](https://github.com/w3c/csswg-drafts/commit/f5170788ce7777e75ed3d2a16fb856e3c8bf10b7) (2026-08-06)
- [typo](https://github.com/w3c/csswg-drafts/commit/87b44e016626bbbf5c55953ea622e3fe1483131f) (2026-08-06)
- [stop bikeshed complaining](https://github.com/w3c/csswg-drafts/commit/b414cb076ef2364df644a2652c78e40afdeafc13) (2026-08-06)
- [[css-color-4][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/d528ec68d55e20578ef418085db37bb4a9e907bc) (2026-08-06)
- [[css-color-4][editorial] add generator for the Oklrab Lr vs L diagram](https://github.com/w3c/csswg-drafts/commit/65787fbffd3f1cbba575f744d90f15e6a6422d83) (2026-08-06)
- [[css-color-4][editorial] add a figure #14207](https://github.com/w3c/csswg-drafts/commit/c9ab944a7e7743defe9da30f382e357ace982265) (2026-08-06)
- [[css-color-4] Explain deltaE better, and add deltaEOKr2 #14207](https://github.com/w3c/csswg-drafts/commit/af8338edf72e154f05b57d4c199906358e684db0) (2026-08-06)
- [[css-text-decor-4] Added percentages to `text-decoration-inset` (#14282)](https://github.com/w3c/csswg-drafts/commit/512adad03bbc51c03b47e58c6a21b53b974ad000) (2026-08-06)
- [[web-animations-1] Add summary of relationship between play states and start/hold time](https://github.com/w3c/csswg-drafts/commit/8dc970b1eef7da4890d8c559c85ad02a8edda34e) (2026-08-06)
- [Revert "[css-text-decor-4] Updated the value for `text-decoration-inset` (#14269)"](https://github.com/w3c/csswg-drafts/commit/96dadf1df19e764ddc0fd78b728fad626e944cc6) (2026-08-05)
- [[css-text-decor-4] Updated the value for `text-decoration-inset` (#14269)](https://github.com/w3c/csswg-drafts/commit/2d923a4d630c7e396bbe0fa26bee20ff051e8e0d) (2026-08-05)
- [[web-animations-1] Update changelog](https://github.com/w3c/csswg-drafts/commit/06cc4643ee5556a8174e8d732b947ef56272a0b2) (2026-08-05)
- [[web-animations-1] Add missing closing div tag](https://github.com/w3c/csswg-drafts/commit/44b9fc8ee208dd18c7c801a0586fcd4b878fb38f) (2026-08-05)
- [[web-animations-1] Add annotations describing exceptions thrown by the API](https://github.com/w3c/csswg-drafts/commit/aafe0da6a622b9db43a38c4dd1410a0690c0a429) (2026-08-05)
- [[css-navigation-1] Apply CSSWG resolutions (#14264)](https://github.com/w3c/csswg-drafts/commit/3845cfb3fcb0ecec6ca83bbe8675a71d536f7270) (2026-08-04)
- [[css-over-flow-5] Introduce scroll-axis-lock (#14152)](https://github.com/w3c/csswg-drafts/commit/dd4d35400b94d85260de2bc4504bc08c460c865e) (2026-08-04)
- [[css-multicol] Drafting implementaion report](https://github.com/w3c/csswg-drafts/commit/f3f92fec735b6a31fd3d823a05b32200a00cdf04) (2026-08-04)
- [[css-multicol] Initial draft implementation report](https://github.com/w3c/csswg-drafts/commit/b8c37b8972e38a5bd2824f559b4ecac40959a6e6) (2026-08-04)

---

# Vigilancia semanal de CSS — 2026-08-17

## MDN Web Docs — cambios en la referencia de CSS
- [Fix stacking context hierarchy diagram (remove non-context) (#45159)](https://github.com/mdn/content/commit/d1a90acef8a6fb1f75a3e4d937f78d7038d7bfc4) (2026-08-17)
- [Fix content issues (#45143)](https://github.com/mdn/content/commit/b6de98eb9cd52ce7e37f22a340352f0af4c9d597) (2026-08-14)
- [fix: soften 'never' in pointer-events:none description (fixes #44565) (#44566)](https://github.com/mdn/content/commit/b9c07e549a6e66272c589a254ebcd5a8c91f37a5) (2026-08-14)
- [Avoid using the same id as tag name without visible HTML (#42159)](https://github.com/mdn/content/commit/6f1b699dd8891431bbfe0bc3bb803f929fa6032e) (2026-08-12)
- [fix(css): clarify wbr line breaking behavior (#45103)](https://github.com/mdn/content/commit/d4569d185ccab9b722eb849c033ef69f8f44d107) (2026-08-12)
- [Editorial review: Chrome 149 User action pseudo-class top-layer boundary (#44615)](https://github.com/mdn/content/commit/c62181855c91ac0435dea5fa759a250e1dea4f8b) (2026-08-12)
- [Make arithmetic operator formatting consistent in CSS docs (#44335)](https://github.com/mdn/content/commit/11c522da37b7469cbce26bbe220936aec1d372d0) (2026-08-12)
- [Editorial review: Add notes about web app scope system accent color (#44678)](https://github.com/mdn/content/commit/4d49c28381a2b736e205215b75388945e44a028c) (2026-08-12)
- [Added documentation that sibling combinators to the right of :scope never match (#43743)](https://github.com/mdn/content/commit/e8310a9d2806a4aebf457f75eec4671e14e47e44) (2026-08-11)
- [docs(css): rename masonry guide to grid lanes (#45049)](https://github.com/mdn/content/commit/b02c4fe0f8c485fa3fd0af10005310aaecef64ca) (2026-08-11)
- [Intro to css values (#44937)](https://github.com/mdn/content/commit/a5531a7b1fa30ab1de952ffff619a9830eb1c1a9) (2026-08-11)
- [docs(css): clarify negative lookahead analogy (#45080)](https://github.com/mdn/content/commit/ebc0a01b494e58ada6d89a5f94141cdcba7efbc7) (2026-08-11)
- [Removes reference to masonry values (#44663)](https://github.com/mdn/content/commit/2f710bc43d966483d0204330b14f841b440a6b60) (2026-08-11)

## CSSWG Drafts — cambios en especificaciones
- [[text-decor-4] Added example images for percentage insets](https://github.com/w3c/csswg-drafts/commit/015294489d1da98c14e19f09a2fa453587f352ba) (2026-08-17)
- [[css-sizing-4] Use the %-resolving ancestor, not parent. #13260](https://github.com/w3c/csswg-drafts/commit/f7ac17a5703733e920b390075e953e4850e11171) (2026-08-14)
- [[css-text-4] Post publication bump](https://github.com/w3c/csswg-drafts/commit/1d1378d18c1ff9a02e77abc3424f9f9ef330e6a5) (2026-08-14)
- [[css-text-3] Post publication bump](https://github.com/w3c/csswg-drafts/commit/e2a76bde01e77f714a8f22e9866d8c636b482a6f) (2026-08-14)
- [[css-text] Bikeshed fix](https://github.com/w3c/csswg-drafts/commit/7f20270458a3465247975f580d7c52226489d1fc) (2026-08-14)
- [[css-text-4] Be explicit that we're using the script property and its extension (#14333)](https://github.com/w3c/csswg-drafts/commit/961075636a7da7b46c3e6faf7d33bcec10d3b48f) (2026-08-14)
- [[css-text] Clarify interaction between conditionally and unconditionally hanging](https://github.com/w3c/csswg-drafts/commit/4e4398bb9783a90663b641285d2a179dfd1c54ae) (2026-08-14)
- [[css-text] Tweak example styling](https://github.com/w3c/csswg-drafts/commit/5904384b63222fa3357f36d799a1076b7f1086ca) (2026-08-14)
- [[css-text] extra visuals for example](https://github.com/w3c/csswg-drafts/commit/9883ac53f0b3a09e00707e4794972d4742c2629a) (2026-08-14)
- [Remove flex and grid from margin-trim, as resolved in #13731](https://github.com/w3c/csswg-drafts/commit/16a494b33c886b64488c5c724d5bcbcac2b55ead) (2026-08-06)
- [[css-text-4] hyphenate- properties can't accept negative integers #12517](https://github.com/w3c/csswg-drafts/commit/3bee580622d20043eb9723a942b3acf73a6d7840) (2026-08-13)
- [[css-text-4] Rename avoid-orphans to avoid-short-last-line #11283](https://github.com/w3c/csswg-drafts/commit/a36be2a3c6079aae6a6eeb61baa80bdb3e5d598e) (2026-08-13)
- [[css-overflow-3] Add text rendering example to ink overflow section. #8649 #10066](https://github.com/w3c/csswg-drafts/commit/a2269e25513e5915de6c5196029fee5d7e39ee29) (2026-08-13)
- [[css-text] Update letter-spacing example to newest spec](https://github.com/w3c/csswg-drafts/commit/0a4eb5b685fa7646d41239893427c513fd5c2754) (2026-08-13)
- [[css-text-4] Exclude Hangul (and all Wide characters) from non-ideographic letters #9979](https://github.com/w3c/csswg-drafts/commit/067ad409711bbe6dde4f401dd0b152cd766cbbf3) (2026-08-13)
- [[css-text-3][css-text-4][editorial] Fix bikeshed links](https://github.com/w3c/csswg-drafts/commit/4f8fc6966b36ff70bd9f6568b2a3b353dabce014) (2026-08-13)
- [[css-text-4] Move definitions to the section where they're used](https://github.com/w3c/csswg-drafts/commit/09edb4dd7a908d3c8e219aa9b5cbd88888f340cc) (2026-08-13)
- [[css-text] Fix markup](https://github.com/w3c/csswg-drafts/commit/8808757cbc5b4ef902cd786efc49edb93ccb372d) (2026-08-13)
- [Ensure vt scope qualifies for layout containment (#14327)](https://github.com/w3c/csswg-drafts/commit/85533a87cb020d6f2ffd6e718506a78f0902e169) (2026-08-13)
- [[css-values-5][editorial] Give an informative mention of the element-scoped behavior in functions.](https://github.com/w3c/csswg-drafts/commit/f857f237909fcde8987ff929be85eee4285ecf36) (2026-08-12)
- [[css-text-4] Add bidi example for text-autospace #10803](https://github.com/w3c/csswg-drafts/commit/2c10daaaeccb536d0b5fe77a66e2123229f07ef3) (2026-08-12)
- [[css-text-4] plain-text copy&paste and text-autospace](https://github.com/w3c/csswg-drafts/commit/45b1ed082f52e1fcd77370f83d5fde400c27ab70) (2026-08-12)
- [[css-text-4][editorial] Reorder dfns and fix wording](https://github.com/w3c/csswg-drafts/commit/531871bd9d8b81d51ac9e24d87767c35407f9cfb) (2026-08-12)
- [[css-text-3][css-text-4][editorial] Move paragraph](https://github.com/w3c/csswg-drafts/commit/9c34dbecefe8c22e612c8c338a7372b7987b5cb2) (2026-08-12)
- [[css-text-3][css-text-4] Switch letter-spacing from between letters to around letters #10193 (#14315)](https://github.com/w3c/csswg-drafts/commit/1fa76c0ae9b5f76456504caf6f373dcce84a525b) (2026-08-12)

---

# Vigilancia semanal de CSS — 2026-08-24

## MDN Web Docs — cambios en la referencia de CSS
- [typo: block and index flow (#45285)](https://github.com/mdn/content/commit/2c6196c0352ac439f13adc6a0a83d79993ef5a1e) (2026-08-24)
- [Fix typos (2) (#45282)](https://github.com/mdn/content/commit/1474534461893381d54c502e655f334b5568e597) (2026-08-21)
- [Grammar: use 'an' before vowel-sound initialisms (HTTP, SVG) (#45269)](https://github.com/mdn/content/commit/44a853a7fce4ef042b6eeddc96f0a587f25704d3) (2026-08-21)
- [chore: remove unnecessary deprecated_header macros (#45259)](https://github.com/mdn/content/commit/ca6052779ddca9f6d99665f12c39aa2d85d85733) (2026-08-21)
- [create description and live example for flex-flow (#45227)](https://github.com/mdn/content/commit/b5f3a5af4e7d3bc396ca5dbf159cadaa114f3fd9) (2026-08-19)
- [fix(css): correct invalid media query syntax in @custom-media example (#45238)](https://github.com/mdn/content/commit/6b0dc010f6c32a23b54aef95094cee9ec0e1b7b5) (2026-08-19)
- [Fix history.go() link on :target page (#45237)](https://github.com/mdn/content/commit/42f8ef9d26f9a76723a0379a2e7c946db496f27e) (2026-08-19)
- [docs(css): Improve contain: paint's clipping bounds description (#45138)](https://github.com/mdn/content/commit/65ecf8a285c4139f902eae63ececc6796eb98eaa) (2026-08-18)
- [docs(css): clarify border-image-slice example source image (#45037)](https://github.com/mdn/content/commit/edb731bcb1ee26be7a4da56cc5b79e552b78865a) (2026-08-18)
- [New pages: rule-break properties (#45095)](https://github.com/mdn/content/commit/65de0b20f182edef16b58da2df80112b39787a04) (2026-08-18)
- [Editorial review: Document the flex-wrap balance keyword and flex-line-count property (#44896)](https://github.com/mdn/content/commit/ae836b44d9faa0e9f581631ed1dcccd2a502b618) (2026-08-18)
- [Module example update: CSS gaps (#45091)](https://github.com/mdn/content/commit/3db375935d88624f69f3ed3977a4508be10642b3) (2026-08-18)
- [Fix incorrect media feature name in @custom-media example (#45127)](https://github.com/mdn/content/commit/d9ed0d5c39f33dcc48cd7b5710ab59a9701bafd9) (2026-08-18)
- [Document `font-family: monospace` font size quirk (#45060)](https://github.com/mdn/content/commit/0631b5e26979eca4d1505d4762fd3ad77fb329de) (2026-08-18)
- [make color-interpolation-method optional and add fallback example (#44904)](https://github.com/mdn/content/commit/138b6273756ffe17de769b760cd2dd23e1301c7d) (2026-08-18)
- [added release note for progress() (#45198)](https://github.com/mdn/content/commit/2cd2b1303d15452b977a309a9d4e6618d20fc0c0) (2026-08-17)

## CSSWG Drafts — cambios en especificaciones
- [[css-image-animation][editorial] Clarify phrasing](https://github.com/w3c/csswg-drafts/commit/1f08d79d0780def6a7831a523e7addd1ff7693fa) (2026-08-24)
- [[css-image-animation=] Drop distinction between content and decorative images](https://github.com/w3c/csswg-drafts/commit/0eb48905bfc4b60d60a825602530413966af1eb2) (2026-08-24)
- [[css-forms-1] Rename field-text to field-content (#14361)](https://github.com/w3c/csswg-drafts/commit/a15d7f71cde12307e36424147e2e17f060240544) (2026-08-22)
- [[css-mixins-1] Drop @macro and @result. Introduce @private. #14004 #13727 #13524 #13680 #14243](https://github.com/w3c/csswg-drafts/commit/27fd597de31a8c43234f99f58983e4af3d1f9282) (2026-08-21)
- [[css-mixins-1] Remove @macro (mixins cover the use-cases now). #13680](https://github.com/w3c/csswg-drafts/commit/16d7b76ce3a31ceaf2fa732d89f92f73ccc5d58f) (2026-08-20)
- [[css-values-5] ident() is now an arbitrary-substitution function. #14213](https://github.com/w3c/csswg-drafts/commit/5c4e0fcccf0e4cd01810688dbd72b84faa98788e) (2026-08-20)
- [[css-values-5] Rename toggle() to cycle(). #14288](https://github.com/w3c/csswg-drafts/commit/de6672a19fc3d1f686c99b6c570417ac8b13898d) (2026-08-20)
- [[css-values-4] Define 'numeric functions'. #13978](https://github.com/w3c/csswg-drafts/commit/0d7ba31e7f7202a5f1d22c49a38fce5938a43820) (2026-08-20)
- [[css-values-4][editorial] Fix linking error](https://github.com/w3c/csswg-drafts/commit/f90b03b370d71b0bcdc5d84bca1608d35199fe09) (2026-08-20)
- [[css-values-4][editorial] Fix doubled definition of <string>.](https://github.com/w3c/csswg-drafts/commit/df3d4f5a6d79628b4a744ddf1951415a758d28a0) (2026-08-20)
- [[css-link-params-1] Switch to using fragment directives. #14235](https://github.com/w3c/csswg-drafts/commit/e3d2bf1ff9813d8ac372e43ab664c819ba9ade81) (2026-08-19)
- [[css-values-5][editorial] Move an example further up in the random() section.](https://github.com/w3c/csswg-drafts/commit/8b6ae6dc30cf56bda5712f65bba460c0caaf1f54) (2026-08-12)
- [Move Viewport example](https://github.com/w3c/csswg-drafts/commit/2f73df31866c23e12acbbdf3289cb2e3f1b3d35c) (2026-06-09)
- [Move definition of Visual Viewport from CSSOM-View](https://github.com/w3c/csswg-drafts/commit/fdc2288cc8aae4448a74f37309f1e89bfdc6fc1c) (2026-05-11)
- [[selectors-5] Define the class prefix selector. #10001 #14291](https://github.com/w3c/csswg-drafts/commit/966052ca1f1848c4653ce121c74a47221181da93) (2026-08-18)
- [linewrapping](https://github.com/w3c/csswg-drafts/commit/357d572678933fb2e625fdb4a7920c36af4af878) (2026-08-18)
- [Clarify timeline-trigger-source: none](https://github.com/w3c/csswg-drafts/commit/79b16ee1fa2a5fa0c8da3c7cf5a4132d60e8e344) (2026-08-18)
- [[css-view-transitions-2] Change view transition pseudo elements to be fully styleable (#14132)](https://github.com/w3c/csswg-drafts/commit/48a548cdf1e924afb69a2d9e9c68a421575106f4) (2026-08-18)
- [[css-fonts-4][editorial] Fix formatting, update changes](https://github.com/w3c/csswg-drafts/commit/7539965d98f6a6aae2933753b28aa505288a14d4) (2026-08-18)
- [[css-animations-2][editorial] A single animation-delay value resets animation-delay-end (#14336)](https://github.com/w3c/csswg-drafts/commit/0879935226cf9b44a12d72a7f0173f80e3afbd27) (2026-08-18)
- [[css-fonts-4] clarify the suitability of system-ui (#14326)](https://github.com/w3c/csswg-drafts/commit/2cb84cd81b0bdabd20a2a4f6e705989bd5b53487) (2026-08-17)

---

# Vigilancia semanal de CSS — 2026-08-31

## MDN Web Docs — cambios en la referencia de CSS
- [Use the one-word noun forms dropdown, checkbox, and others (#45409)](https://github.com/mdn/content/commit/26fb7eaa7b398a35c2463fa15ab6ccfa46a9e06d) (2026-08-31)
- [Fix verb forms and its possessive (#45406)](https://github.com/mdn/content/commit/4ad860d817cf6d8ca24f41b3846b29e158934d27) (2026-08-31)
- [Flex-shrink example summary - more precision in explanation (#42583)](https://github.com/mdn/content/commit/85d26079214ccd6171a472cf2389211c3b0d7e96) (2026-08-30)
- [Synchronize with BCD v8.0.13 (#45363)](https://github.com/mdn/content/commit/f8759faac983abbcd8276fd45ae881bb39efdf7a) (2026-08-29)
- [Fix subject-verb agreement and a wrong preposition (#45381)](https://github.com/mdn/content/commit/f78ca75460fbdbc7f17b6e366dad47b9760054b0) (2026-08-28)
- [Fix broken verb phrases missing be (#45380)](https://github.com/mdn/content/commit/db443a6062d0e858a62af2f9a3a7558335ffd2dd) (2026-08-28)
- [Fix subject-verb agreement, prepositions, and a possessive (#45372)](https://github.com/mdn/content/commit/30e0adab23668217555b7ed37df7e6e61b002bf3) (2026-08-28)
- [Use American English spelling for Labelling, Stencilling, and other leftovers (#45368)](https://github.com/mdn/content/commit/11a5944cd0a3bf015b2ee9c7ee4c55025dd878ca) (2026-08-28)
- [Use the same CSS counter interactive example for counter-increment (#45331)](https://github.com/mdn/content/commit/fd30a91f7c0f5bc65445dd931ec9754806bbd5fb) (2026-08-27)
- [standardize "CSS shorthand property" (#45351)](https://github.com/mdn/content/commit/5381238460a48ff323a93e652d15cb62598f0262) (2026-08-27)
- [Use American English spelling for Cancelling, greyed, and bevelled (#45355)](https://github.com/mdn/content/commit/d19dec85109590176f946fcceef48c787d578b1e) (2026-08-27)
- [Fix allows to grammar by adding the missing object (#45348)](https://github.com/mdn/content/commit/56f3d7018159127dbe92842413fb45d0aa7e8193) (2026-08-27)
- [Revert incorrect line removal in grid guide (#45344)](https://github.com/mdn/content/commit/0f31456d7b82342100cef65812b413ec6f2fa352) (2026-08-27)
- [Fix small prose errors (#45349)](https://github.com/mdn/content/commit/b2a7378d76136b568fe9414f46abda899b2bf700) (2026-08-27)
- [Use American English spelling for fulfils, signalled, and other inflected forms (#45346)](https://github.com/mdn/content/commit/e1e7e2ac2cb1e40293c32c24bc0667905e9a7a04) (2026-08-27)
- [Fix its/it's and word-choice typos in prose (#45342)](https://github.com/mdn/content/commit/ba3c8980510073ee92674aa71cb2c8c5b71294ab) (2026-08-27)
- [Use American English spelling for grey (#45343)](https://github.com/mdn/content/commit/28f5f3b9b463fa842fa686ccc73c9e1d9b06282b) (2026-08-27)
- [Use American English spelling for cancelled and cancelling (#45340)](https://github.com/mdn/content/commit/77ea71add6054857698eb7ac1bfec8c7afe9ad4f) (2026-08-27)
- [Improve the CSS Grid Lanes description (#45319)](https://github.com/mdn/content/commit/6ddfa5bed55ec6dc6f506ea9d894c2b449617e55) (2026-08-27)
- [fix(css): consolidate nested grid example (#45326)](https://github.com/mdn/content/commit/53c478fc15049796fd7de95d99251e17d3607271) (2026-08-27)
- [Use American English spelling for signalling, labelled, and colour (#45334)](https://github.com/mdn/content/commit/b3cd597b58940518a7712487ce94efc0881cb549) (2026-08-27)
- [Use American English spelling for amongst, learnt, and spelt (#45333)](https://github.com/mdn/content/commit/3143a6094e7b87cf1a96b61f9551fb4d95049777) (2026-08-27)
- [Fix typos in prose (#45335)](https://github.com/mdn/content/commit/e5cd1cab36e2fdcf5dfe28e10b0a7cb235354e62) (2026-08-27)
- [Synchronize with BCD v8.0.12 (#45336)](https://github.com/mdn/content/commit/e316526e520d8163e9151dca8973eb777b5285e0) (2026-08-27)
- [docs(css): scrollbar-color overrides ::-webkit-scrollbar via its computed value, and it inherits (#45246)](https://github.com/mdn/content/commit/2e2dfb27a085911dd64aa4798d4a1071660c2397) (2026-08-26)

## CSSWG Drafts — cambios en especificaciones
- [[css-fonts-4] Use the ital axis when matching font-style: italic #12836](https://github.com/w3c/csswg-drafts/commit/5d2c1174100094cc514c0b270fa671107ce8cc59) (2026-08-30)
- [[css-color-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/37cc7367ae86722feddacdd1a0be5f6884a274e7) (2026-08-30)
- [[css-color-4][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/11836b6c4414fa6a22676bf7136f2089ab062143) (2026-08-30)
- [[css-color-4] Explain relationship between progress and quantities, in color interpolation. Define linear interpolation precisely. #14201](https://github.com/w3c/csswg-drafts/commit/6590213d412888a817cde1028c9227ae56f830d2) (2026-08-30)
- [[css-overflow-5][editorial] Removed mention of CSS Overflow 4 from middle truncation explainer](https://github.com/w3c/csswg-drafts/commit/8fe035fe18fe98a62becff96df0e55dc3a5c1033) (2026-08-29)
- [[css-fonts-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/0dba269181941a3e5db62118dbf50695fdaff455) (2026-08-28)
- [[css-fonts-4][editorial] Fix typo shorthand/longhand #14398](https://github.com/w3c/csswg-drafts/commit/e09a98f1cb0ce801687fa6f757c97a552f719d1f) (2026-08-28)
- [[css-fonts-4] Added font-synthesis-position to the list of font-* properties which cascade independently #14397](https://github.com/w3c/csswg-drafts/commit/ebcbf2f77e52e9a5dc78d6d8bc682268d1aef376) (2026-08-28)
- [[css-overflow-5] Add middle truncation explainer.](https://github.com/w3c/csswg-drafts/commit/22c52e6299e9e2952e069f1fa5f23772c5a59682) (2026-08-17)
- [clarify applicable value range](https://github.com/w3c/csswg-drafts/commit/86ff5dd6478d7261084361d60357b8676a4d0caf) (2026-08-14)
- [describe hwb in pseudo code](https://github.com/w3c/csswg-drafts/commit/65e3a25d6e2b83ab271df806b6f29c96ff2843f0) (2026-08-02)
- [Update css-color-4/Overview.bs](https://github.com/w3c/csswg-drafts/commit/cc6f064b2418a872e75226648c61f562933780e5) (2026-07-31)
- [[css-color-4] set chroma to 0 when converting powerless hue to missing](https://github.com/w3c/csswg-drafts/commit/47cc16e5131c7aeb4367ab391417ef23d4b9451d) (2026-07-31)
- [[css-fonts-4][editorial] Linkify references to @font-face descriptors (#14389)](https://github.com/w3c/csswg-drafts/commit/e87f13d5f9206a72f06f14ddde555b92e4c60ee6) (2026-08-25)
- [[css-color-4] clarify interpolation steps (#14374)](https://github.com/w3c/csswg-drafts/commit/0c30463779532a943bb254a31bd554309257752f) (2026-08-25)
- [[csss-color-4] use html blockquotes (#14375)](https://github.com/w3c/csswg-drafts/commit/fc114d174bab2ffd661d20d5186976b14fbeb673) (2026-08-25)
- [[css-image-animation] Fix link](https://github.com/w3c/csswg-drafts/commit/4619b8cae8a91141379f3a4364d371ae80e4c5de) (2026-08-25)
- [Rename :nav-source to :navigation-source (#14385)](https://github.com/w3c/csswg-drafts/commit/d27273c97b4a3b54277198bb93dfb2302842d72b) (2026-08-24)
- [Update procedure for determining if at a progress timeline boundary (#13819)](https://github.com/w3c/csswg-drafts/commit/5d693d4241f669451e395b7a57663b53ed199719) (2026-08-24)
- [[css-image-animation] Drop distinction between content and decorative images from explainer](https://github.com/w3c/csswg-drafts/commit/10488e373bcd89d8b9c9bf794540b139f555b0d5) (2026-08-24)
- [[css-image-animation] Clarify statement about exposing info](https://github.com/w3c/csswg-drafts/commit/d4fd9b01a87356432dcba44cf5bb9a7f0526960b) (2026-08-24)

---

# Vigilancia semanal de CSS — 2026-09-07

## MDN Web Docs — cambios en la referencia de CSS
- [Fix layout containment live sample so the float overlaps card 3 in all browsers (#45549)](https://github.com/mdn/content/commit/316367d0a304cf967691602672795825c05f835a) (2026-09-07)
- [Use nor with neither (#45513)](https://github.com/mdn/content/commit/870fe25a3e6ed1a44222c52dd8a992b731c1a383) (2026-09-07)
- [Fix wording for return value of anchor() function (#45532)](https://github.com/mdn/content/commit/25ad29eedf5897f5b0ca23c3295261cbd01c6031) (2026-09-07)
- [New page: column-rule-inset-cap-end (#45204)](https://github.com/mdn/content/commit/0cd2f481d60b79bc5272134d5d653bf088863d0d) (2026-09-07)
- [Thank you!](https://github.com/mdn/content/commit/1551c09756bad6ad2772ce8ed6a934ae4e309642) (2026-09-07)
- [fix: resolve weekly spelling check findings (#45542)](https://github.com/mdn/content/commit/8a13259a44523cd17b4fe347088b62c6d7a35265) (2026-09-07)
- [Fix position-try-order page (#45488)](https://github.com/mdn/content/commit/7c56e442e76d472eff1c6a06eb5432bb11a47f3e) (2026-09-06)
- [Fixed type name inconsistency (#45531)](https://github.com/mdn/content/commit/9b7a110e601556b82af6b5d46f01c757c5a11719) (2026-09-06)
- [Made it clearer that the color list feature of color-mix is experimental (#44408)](https://github.com/mdn/content/commit/b01888f5bfa93e23fdf398afc3073d61d6d3c832) (2026-09-06)
- [Fix typos (#45523)](https://github.com/mdn/content/commit/3fbc8b2ba17c1cf331fb67ce2e6561b15bf4f197) (2026-09-05)
- [Use cannot as one word (#45512)](https://github.com/mdn/content/commit/c9f3d85f24d7839c9fe36a68d8042d088d906147) (2026-09-05)
- [Add missing space after sentence-ending period (#45510)](https://github.com/mdn/content/commit/c26d4cc8e9b10c504587531c49fa82b7b646be18) (2026-09-04)
- [Add missing period to the abbreviation etc. (#45511)](https://github.com/mdn/content/commit/e2c34c75df6238fbeff790100cea1ab7e552e49e) (2026-09-04)
- [Fix typos (#45509)](https://github.com/mdn/content/commit/f0179562ad8e2a4dd1f0916c529792198d7e06b2) (2026-09-04)
- [Fix a typo in the CSS math function notes (#45457)](https://github.com/mdn/content/commit/daa035392f8466e6d75f290d9ffa4317adca4070) (2026-09-02)
- [Fix missing preposition typos (#45459)](https://github.com/mdn/content/commit/9505c8d1370343fb65affa01657f27751ab59103) (2026-09-02)
- [Fix missing articles, a plural, and a tense (#45447)](https://github.com/mdn/content/commit/07758d01509695fe45ccc3f7687f6597dc3d9e2a) (2026-09-02)
- [Document no-clamp in progress() (#45427)](https://github.com/mdn/content/commit/d35a7643766c8f8d1d92044ca771dbf8dc843906) (2026-09-01)
- [font-size-adjust does not just affect fallback (#45378)](https://github.com/mdn/content/commit/032208d4eb693c082d62e570f80ed5542325bbb6) (2026-09-01)
- [Use fall back as the verb and fallback as the noun (#45407)](https://github.com/mdn/content/commit/61f27416f7cfa79bd102042eeb3e44fe629d9c95) (2026-08-31)
- [fix(css): correct flex-shink typo in flex-shrink docs (#45414)](https://github.com/mdn/content/commit/efbef0da1dbe29be125eb7db0b831a4e4bd9220d) (2026-08-31)

## CSSWG Drafts — cambios en especificaciones
- [[css-fonts-4] Color interpolation method is optional, like color-mix(). Simplify production. #14452](https://github.com/w3c/csswg-drafts/commit/74205fe81246bfe9447e33767fc89754c0b41466) (2026-09-07)
- [[css-fonts-4][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/81c50fcb76c30cbffe6af36484531dfc153abe88) (2026-09-06)
- [[css-fonts-4][editorial] Explicit note that palette-mix() of a single palette is valid, rather than an error #14452](https://github.com/w3c/csswg-drafts/commit/10e3aa34dccc1311712684c900e3e389297f25c8) (2026-09-06)
- [[css-fonts-4] Added palette-mix worked example with three palettes, #14452](https://github.com/w3c/csswg-drafts/commit/69e4b51047590c8517d08874b704d7bf8f8f5ac7) (2026-09-06)
- [[css-fonts-4] Bring palette-mix() in line with color-mix(), allowing a list of one or more palettes rather than just two palettes #14452](https://github.com/w3c/csswg-drafts/commit/3f0173752cec4e7eecb8e714bed497d9e4f5ee00) (2026-09-06)
- [[css-align-3][editorial] Fix link consistency](https://github.com/w3c/csswg-drafts/commit/81c27f68690138345b2b3b6af8ccc42dad3dca1d) (2026-09-04)
- [[css-align-3] Make safe alignment for abspos clever #14008 #14172](https://github.com/w3c/csswg-drafts/commit/b80fbd40738499e59a4778cb1c7aaa02cb893605) (2026-09-04)
- [[css-align-3] Add note about partial implementations #13421](https://github.com/w3c/csswg-drafts/commit/56c8677a87aac81b91505a8b1a901e5781728c83) (2026-09-04)
- [[cssom] Remove legacy shorthands from 'preferred shorthand order'. #3109](https://github.com/w3c/csswg-drafts/commit/a1801ba8e8e4f1c0787b572952037ace479e3e88) (2026-08-31)
- [[cssom][editorial] Refactor markup of 'preferred shorthand order' algo.](https://github.com/w3c/csswg-drafts/commit/481a8578920e892501d233bca35ba95b17ea6c81) (2026-08-31)
- [[cssom][editorial] Rename 'preferred order' to 'preferred shorthand order' so it's clearer what it means.](https://github.com/w3c/csswg-drafts/commit/b2d7a2999a14083755ccde6d910572b7c4b23639) (2026-08-31)
- [[cssom][editorial] Lightly rewrite 'serialize a CSS declaration block', factoring out the shorthandifying step.](https://github.com/w3c/csswg-drafts/commit/f6df90531ede82d981a47e18319f86621c20cf43) (2026-08-31)
- [[cssom] Move glazou to Former Editor](https://github.com/w3c/csswg-drafts/commit/192cc27851cc371e4b69f0c6d3f879406a4ccaf6) (2026-08-31)
- [[css-sizing-4][editorial] markup fix](https://github.com/w3c/csswg-drafts/commit/b3205858af672c116b8a799a40dc0c6857347ba9) (2026-09-04)
- [[css-sizing-3][editorial] fix markup](https://github.com/w3c/csswg-drafts/commit/137a8d9d698e5e4a40893e34f9353fefa8d90710) (2026-09-04)
- [[css-sizing-3][css-sizing-4] Update Changes](https://github.com/w3c/csswg-drafts/commit/a21c626c81ca94dc624c1f81c642b1ef4806920a) (2026-09-04)
- [[css-sizing-4][editorial] Add a link to the aspect-ratio issues to the existing issue saying things are still a little uncertain.](https://github.com/w3c/csswg-drafts/commit/7eb3cb56c63e2d0bef321d6fca360cf6849e9f2b) (2026-09-04)
- [[css-values-5][editorial] Tiny markup fixes](https://github.com/w3c/csswg-drafts/commit/23abdab4aba7521d84efc6428466618222de1bd6) (2026-09-04)
- [[css-values-5] Fix error case in *-interpolation(). #14380](https://github.com/w3c/csswg-drafts/commit/f025588c79c5a18577e191c1d208b2a9d5b61f3b) (2026-09-04)
- [[animation-triggers-1] Update animation triggers spec (#14199)](https://github.com/w3c/csswg-drafts/commit/ee8504a986e404bdc02f1d4a0b87d1bf40f86c8e) (2026-09-04)
- [[css-sizing-3] 300x150 does not imply an aspect ratio #7524](https://github.com/w3c/csswg-drafts/commit/727e41bbb44561513cc3e5942bdfb8b2a8ed9203) (2026-09-03)
- [[css-values-5] Fix the obvious missing case of an impossible ident. Closes #14399](https://github.com/w3c/csswg-drafts/commit/923794988c1e691633a4528f4ce28f2d2b2f305b) (2026-09-03)
- [[css-mixins-1] Parameters act a local registrations within the function](https://github.com/w3c/csswg-drafts/commit/42cea0fe91dc6cfc8cd8aded26a58271d4c639b7) (2025-10-21)
- [[css-mixins-1] Mixins with no parameters serialize without parentheses. #13015](https://github.com/w3c/csswg-drafts/commit/8089b9c5456845e12996c92497090e99afd7b4a6) (2026-07-31)
- [[css-sizing-4][editorial] Fix spelling, fixes #11840](https://github.com/w3c/csswg-drafts/commit/d091b733661a246dc488c70874693627a41301d4) (2026-09-03)

---

# Vigilancia semanal de CSS — 2026-09-14

## MDN Web Docs — cambios en la referencia de CSS
- [updated the line-clamp property to include new values (#45007)](https://github.com/mdn/content/commit/0451ba52048b172d3c2c1b8b5ce21950384ecbb2) (2026-09-14)
- [Consistent value intro statements #6 (#45588)](https://github.com/mdn/content/commit/6354422058e438a2599e4eab71eaec8eb40850fa) (2026-09-14)
- [Fix implied second keyword for single-keyword position-area values (#45689)](https://github.com/mdn/content/commit/c9f812354ae36bbafc6f6d9b0961f3b25f350f4c) (2026-09-14)
- [Consistency: put shorthand inclusion in description (#45536)](https://github.com/mdn/content/commit/d1cf7346516383565b51a125c064ae3d5d893526) (2026-09-14)
- [Use leftover dropdown as one word (#45680)](https://github.com/mdn/content/commit/09a34cfd2a50cad3d6b520027cbab56f05d4d731) (2026-09-13)
- [Hyphenate leftover low-level modifiers (#45679)](https://github.com/mdn/content/commit/6f5921b2634db4bd565e5e0cd38eafdadb4bb383) (2026-09-13)
- [Use third-party rather than leftover 3rd party (#45661)](https://github.com/mdn/content/commit/d93983dfe60b65633f67fffe04676c241ff92960) (2026-09-12)
- [Hyphenate leftover user-defined modifiers (#45659)](https://github.com/mdn/content/commit/d571e753a6e1aa3f37c775f0308690bc738cdbe6) (2026-09-12)
- [Fix principal and principle mix-ups (#45630)](https://github.com/mdn/content/commit/5f3da7dfeb0b6938fcae8a08fc08f9b8aea1ff65) (2026-09-11)
- [Use complementary rather than complimentary (#45629)](https://github.com/mdn/content/commit/3064cbe8212ea919874fb21120a89657afccba25) (2026-09-11)
- [Technical review: Document text-overflow ellipsis behaving as clip behavior (#45030)](https://github.com/mdn/content/commit/a0ee03344e973471ea75e61dd194221b172d7d5e) (2026-09-11)
- [css/properties/widows: add images of example to clarify consequence (#44438)](https://github.com/mdn/content/commit/e4ed2e4bfb88dab98ae65c44c134e3359b623d9b) (2026-09-11)
- ["Hypertext" is text, not links (#45608)](https://github.com/mdn/content/commit/8e2fe58f37aad757276d6bfdfa8f2a57aac73749) (2026-09-11)
- [Use fullscreen and hardcode as single words, and hyphenate other compound modifiers (#45463)](https://github.com/mdn/content/commit/a23122d0e86fb376234614beb5b350b217068054) (2026-09-10)
- [Consistent values intro #7 (#45590)](https://github.com/mdn/content/commit/22c0b3059ff71d769af670478cc41605581108d1) (2026-09-10)
- [CSS property update: *-gap (#44950)](https://github.com/mdn/content/commit/7b535c422322a8a330bd68075541abfc78efc4b7) (2026-09-10)
- [Move a single-sentence description out of the Try it section on CSS pages (#45601)](https://github.com/mdn/content/commit/3fb9ea0187429234b47cb0385a9515a69757fe63) (2026-09-10)
- [fix(css): simplify Syntax section for nesting selector (#42940) (#45288)](https://github.com/mdn/content/commit/5249290f5d1191482d679f74ee0efdcc108ead9c) (2026-09-10)
- [Add note about list-style inheritance interruption (#42806) (#42817)](https://github.com/mdn/content/commit/c2375c58cf5a6f0fd7053f3cee7cba8bd88a2bbe) (2026-09-10)
- [docs(css): add scroll-padding example for fixed header (#42548)](https://github.com/mdn/content/commit/ab710051a7a7cd8d74123b659a57483c3e8a5948) (2026-09-10)
- [Use WOFF2 examples in @font-face docs  (#44262)](https://github.com/mdn/content/commit/91e08923c809ca8deded3e3294f49bbe1a4a00b3) (2026-09-10)
- [fix: macro syntax errors in three pages (#45574)](https://github.com/mdn/content/commit/de1ffe9d19ce381ed182255fcc8fe0517029cfa2) (2026-09-08)
- [Fix linked blogpost title (#45559)](https://github.com/mdn/content/commit/44eeeccd6f2799db65aedaf2d23290d20057ce9e) (2026-09-08)
- [Remove redundant back after return and revert (#45556)](https://github.com/mdn/content/commit/81a384e18b61c1d1b23d7f58f1fbd8ec3af45558) (2026-09-07)

## CSSWG Drafts — cambios en especificaciones
- [[web-animations-1] Explicity invoke update animation finished state](https://github.com/w3c/csswg-drafts/commit/5db94ab2f11278678b3a5014a7f6a92f3c69ff64) (2026-09-14)
- [Omit percentages from color-mix() serialization when all components have a known percentage, are all equal to each other, and sum to greater than or equal to 100 (#14465)](https://github.com/w3c/csswg-drafts/commit/2a0a9bfb7b602fe94b4794920d6b7cbac03899fe) (2026-09-10)
- [[css-fonts-5][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/63e3e134b8cf63788b38750af897edcb6f6f0222) (2026-09-13)
- [[css-fonts-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/ef7bac077257d0458337c3ae0a4218599fc8fe44) (2026-09-13)
- [[css-color-5][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/f92fb26b697cf4930c04677d4bef0fab31c331e5) (2026-09-13)
- [[css-color-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/11ab50923a2a289647bd869fcea346bc2543a0fb) (2026-09-13)
- [[css-animations-1][editorial] Add missing Previous Version, fix #13805](https://github.com/w3c/csswg-drafts/commit/ae892d8f35ab748ee1540e8c52be75cc521624ed) (2026-09-13)
- [[css-content-3]: Allow <symbolic-counter-style> in content syntax](https://github.com/w3c/csswg-drafts/commit/b65dfa54b6123d9b491c19844df0ac71ddf24b97) (2026-08-19)
- [[web-animations-1] Fix 'process a keyframe-like argument' to handle null/undefined](https://github.com/w3c/csswg-drafts/commit/86dfbf60a9b4dda0de3a015afbc26e9932baea3b) (2026-09-11)
- [[css-fonts-4] Collapse some dupes, explicitly exclude line-height and font-variant-emoji. #14396](https://github.com/w3c/csswg-drafts/commit/d10199364d57cf39f54a99608c5c84693e77d2db) (2026-09-11)
- [[css-sizing][css-anchor-position-1] Follow-up on consolidating sizing values with <box-size>](https://github.com/w3c/csswg-drafts/commit/20e4b1819eb43a9b46c4ecb4e4809eb2952b1da6) (2026-09-06)
- [[css-link-params-1] Refer to <url>, not url(). #8276](https://github.com/w3c/csswg-drafts/commit/6d99dc28c4ab0f0721a7f768a79af8b9021f5084) (2026-09-10)
- [[css-link-params-1] Define attr()-tainting for param()/env(). #14063](https://github.com/w3c/csswg-drafts/commit/6bd010d319bccdb05b0658ef177139d863b29523) (2026-09-10)
- [[css-link-params-1][editorial] Markup fix](https://github.com/w3c/csswg-drafts/commit/a085c2bae2615f04290415ca30bdb0e0e64a20c0) (2026-09-10)
- [[css-link-params-1] Define that different link params on the same URL have to work correctly. #14247](https://github.com/w3c/csswg-drafts/commit/50d067527a4142555230c423f3f107881943990d) (2026-09-10)
- [[css-link-params-1] Define what 'color' and 'accent-color' do to the linked resource. #14447](https://github.com/w3c/csswg-drafts/commit/ceb9750bc94e10b47d8257df8405cd35df92d995) (2026-09-10)
- [[css-link-params-1] Add a <<css-type>> parameter to param(), and define how values resolve to used values when possible. #14436](https://github.com/w3c/csswg-drafts/commit/3c87fdb7bb631b1f430a3d491d88433b10e3d5d1) (2026-09-10)
- [[css-link-params-1] Rearrange the sections to group the CSSy methods together, altho it's not the sorting order.](https://github.com/w3c/csswg-drafts/commit/f8e7b56911de5570b1dbc82b035376daba8ab29c) (2026-09-10)
- [[css-link-params] Extract param() definition to its own heading, add color/accent-color, and a matching --foo default value. #14447](https://github.com/w3c/csswg-drafts/commit/38a166e8d2619c2c15caa165d1381ecfe4de605a) (2026-09-10)
- [[css-image-animations] Discuss interaction of pseudo-class with global setting (#14388)](https://github.com/w3c/csswg-drafts/commit/2a21c372dedafbf148f53cde7238431e7eb87b4e) (2026-09-10)
- [[css-gaps-1] Define rule-break: normal for grid lanes #14169 (#14460)](https://github.com/w3c/csswg-drafts/commit/ec946746f430576435a2ffc6c14301b76e518e97) (2026-09-09)
- [[css-color-4][editorial] Need 5 decimal places in the equivalency example, to be under the epsilon](https://github.com/w3c/csswg-drafts/commit/43249f125e00404eff0ed85b580a372992e67545) (2026-09-09)
- [[css-color-4] Added many worked examples of equivalent colors](https://github.com/w3c/csswg-drafts/commit/b84e6a9fa82be33e540a24a96e47564eee81c65e) (2026-09-09)
- [[css-color-4] Clarified that powerless is when less than or equal to the epsilon (spec consistency)](https://github.com/w3c/csswg-drafts/commit/18434b34e5aab65e8b55dab4bd28d6b79d070832) (2026-09-09)
- [[css-color-4][editorial] Correct explanatory notes on color equivalency](https://github.com/w3c/csswg-drafts/commit/4d4618e15c17bf14d746c8505edfb3d2907787ab) (2026-09-09)

---

# Vigilancia semanal de CSS — 2026-09-21

## MDN Web Docs — cambios en la referencia de CSS
- [Add CSS display: grid-lanes values (#45016)](https://github.com/mdn/content/commit/1017b716a13c17fb4afcc2aefc904692fa670460) (2026-09-21)
- [Fix typo in `@container` rule description (#45797)](https://github.com/mdn/content/commit/dc6f92b8877c1c53c187ad6cb6ba677db3ab179a) (2026-09-21)
- [FIX TYPO from 'effect' to 'affect' (#45803)](https://github.com/mdn/content/commit/13d38933aaeea619fe441656e9d8e1bec263331b) (2026-09-21)
- [Fix typos in CSS animation shorthand reference (#45786)](https://github.com/mdn/content/commit/a8ef14ed998f5554b834200ba9b0ff0425765416) (2026-09-20)
- [fix(css): remove duplicated word in column-gap description (#45788)](https://github.com/mdn/content/commit/82406a500abd9cd9c9469d9180e62cf9a37deb50) (2026-09-20)
- [Add a font declaration so that the differences are visible in all browsers (#45789)](https://github.com/mdn/content/commit/874031f6f50908d8679b8debc6bbd807870c8dbb) (2026-09-20)
- [Synchronize with BCD v8.1.2 (#45766)](https://github.com/mdn/content/commit/76c2e04d720aa8260ba7d75788ed96776aac35c6) (2026-09-18)
- [Use CSSSyntax macro on `param()` CSS function page (#45738)](https://github.com/mdn/content/commit/216676f18e04a1adcc31fa22b5878b39338671cd) (2026-09-18)
- [Fix JS code issues (#45754)](https://github.com/mdn/content/commit/9fac65196ac2b9a26afabbcb7f14fd58621916ae) (2026-09-18)
- [Reset-only sub-properties (#45683)](https://github.com/mdn/content/commit/3f221b9845703eb21db70cdc321f843d5c1c072b) (2026-09-17)
- [Fix redirects: iana.org (#45755)](https://github.com/mdn/content/commit/a4c63d2855b2f557e7d1ee821dee65011d569a41) (2026-09-17)
- [Fix redirects (#45757)](https://github.com/mdn/content/commit/03e93e0948768ea78474e77a53795698ebca5836) (2026-09-17)
- [uniform syntax: /* Keyword values */ (#45727)](https://github.com/mdn/content/commit/880c2c4b113c6fe127ca3ae3603a56ef7a2eb9a6) (2026-09-16)
- [Fix a typo: `animate` to `animation` (#45734)](https://github.com/mdn/content/commit/0937bc9595c0cc914b82ae9c56b7e1cc52209f25) (2026-09-16)
- [Editorial review: Document the text-fit CSS property (#45196)](https://github.com/mdn/content/commit/8e307de115d41e9214fcacbd7fe89532756816b4) (2026-09-16)
- [updated the definition of <dashed-ident> for timeline scopes (#45567)](https://github.com/mdn/content/commit/2a3061b6905ba8a8fe2654e1a6a978bc614bfd66) (2026-09-14)
- [added the named-feature function and features to @supports at-rule (#45593)](https://github.com/mdn/content/commit/ef4050055cbb6ba03fc245947b47d35252bd2376) (2026-09-14)
- [Animation See also: link to module pages (#45702)](https://github.com/mdn/content/commit/84058a6d6c891f39718617e98db2a6db1387096b) (2026-09-14)

## CSSWG Drafts — cambios en especificaciones
- [[selectors-4][editorial] Typo](https://github.com/w3c/csswg-drafts/commit/7b25446fac9b00358a4e887b2543ad77bc1359be) (2026-09-18)
- [[css-images-4] Define that image(<color>) interpolates as <color>. #13913](https://github.com/w3c/csswg-drafts/commit/a6201123f190cb3fa9660ce1af10890e8201ef8c) (2026-09-18)
- [[css-images-4][editorial] Fix big text](https://github.com/w3c/csswg-drafts/commit/89ac71fd9c46f3703cfa121470ce1dbc58d9dfd4) (2026-09-18)
- [[css-forms-1] Apply 4px border-radius to all base appearance controls (#14473)](https://github.com/w3c/csswg-drafts/commit/50c965c30e224f3b8fb7d2310e05b1fea70b8727) (2026-09-17)
- [[css-forms-1] Lighten background colors in dark mode (#14501)](https://github.com/w3c/csswg-drafts/commit/72ad0681f3346991ce0ae9b71d41721ccbfcaba7) (2026-09-17)

---

# Vigilancia semanal de CSS — 2026-09-28

## MDN Web Docs — cambios en la referencia de CSS
- [docs(css): remove duplicate "property" in grid auto-placement guide (#45855)](https://github.com/mdn/content/commit/d6179808aed77188b778b9fbeaa89097978bc318) (2026-09-28)
- [Clarify behavior of 'normal' value in row-rule-break (#45848)](https://github.com/mdn/content/commit/b6f3d1e0efeff683860ea49a89730ef90643e955) (2026-09-25)
- [Rewrite most of `counter-reset` (#45480)](https://github.com/mdn/content/commit/a326384789bf2f13f96506d4e2fdb4688d873cd0) (2026-09-25)
- [rule-inset-cap has two values (#45830)](https://github.com/mdn/content/commit/16bd5315b5fa374b4fa37e3c8907614c987f4275) (2026-09-24)
- [new page: column-rule-inset-junction-end (#45772)](https://github.com/mdn/content/commit/c297ca81510b69e602e8fef4732d558b7ed020b0) (2026-09-24)
- [Add view() function to scroll-driven animations intro (#45820)](https://github.com/mdn/content/commit/f538091795d2ae7ddde4c03d939bd6efb451ef39) (2026-09-22)
- [New pages: CSS `*-rule-inset-cap-*` properties (#45726)](https://github.com/mdn/content/commit/2c2390b77141b960cac32c1843dac4d907e9c6c2) (2026-09-22)
- [Fix grammar and typos in CSS, JavaScript, and SVG docs (#45817)](https://github.com/mdn/content/commit/298079b550c76f20de6611c4ecdde4c30dc68b2b) (2026-09-22)
- [updated the value for `text-decoration-inset` (#45028)](https://github.com/mdn/content/commit/3a04f324f1fb55e3c073c32d0ead28b5803a6284) (2026-09-22)
- [Fix internal links (#45752)](https://github.com/mdn/content/commit/2e0b9415ed31484a4830e214eff9e06e408c7261) (2026-09-22)
- [Add random() to CSS functions page (#45810)](https://github.com/mdn/content/commit/08a5a4313166a8f36f8c0c1320ac970423239b9a) (2026-09-21)

## CSSWG Drafts — cambios en especificaciones
- [[css-color-4][editorial] WPT](https://github.com/w3c/csswg-drafts/commit/bbb1d87033095f792421c668c4211bc4f00cfe93) (2026-09-26)
- [[scroll-animations] make `ViewTimelineOptions.subject` a required member (#14526)](https://github.com/w3c/csswg-drafts/commit/d1232f978ae92d4b4c04c9b4d5fe82cd0f5ddf86) (2026-09-25)
- [[scroll-animations-1] Fix progress calculation for a View Progress Timeline (#10960)](https://github.com/w3c/csswg-drafts/commit/c4def7738dfa46433a522ca362888bb2fd1b26df) (2026-09-24)
- [[web-animations-1] Simplify implicit keyframes and specify their easing](https://github.com/w3c/csswg-drafts/commit/6af231570796919c1d7d731551ba98fc31ff97e3) (2026-09-23)
- [[filter-effects-1] Document Clickjacking Attacks (#13846)](https://github.com/w3c/csswg-drafts/commit/d3e4fc5eced2be0f70c1ba9cb7d23d3c54e2dec6) (2026-09-22)

---

# Vigilancia semanal de CSS — 2026-10-05

## MDN Web Docs — cambios en la referencia de CSS
- [Editorial review: Document scroll-triggered animations (#43158)](https://github.com/mdn/content/commit/4aba58b4ad2745a73054f60b6d649d8e29b7b44d) (2026-10-05)
- [fix height of examples (#45980)](https://github.com/mdn/content/commit/714b29574d287b6501ca3ebffb5f0f5ace0c6368) (2026-10-05)
- [Height of EmbedLiveSample (#45979)](https://github.com/mdn/content/commit/f1e792d66f656c235b3c91a905b58cc7f7f1cca0) (2026-10-05)
- [fix: resolve weekly spelling check findings (#45971)](https://github.com/mdn/content/commit/381fc52124e4be7d5b1bde38be75b95432f59dd7) (2026-10-05)
- [Fix "Handling the return value" example (#44627)](https://github.com/mdn/content/commit/31e1fcaa50ff25bb27d7093758fa7a7088fff1e0) (2026-10-02)
- [New guide: Defining CSS gaps (#44975)](https://github.com/mdn/content/commit/71fd49d60a856bd15c6fe2e8328147c9d3bcc67d) (2026-10-01)
- [Add @supports to column-height property (#45849)](https://github.com/mdn/content/commit/25e50f8d5b36eb86d40916f6f06051671333f3a7) (2026-10-01)
- [Fix JS code problems (#45866)](https://github.com/mdn/content/commit/b60c5dad8cf10d8492f2aff491abb40bf1851b03) (2026-09-30)
- [Update Values lead-in line for text-fit (#45737)](https://github.com/mdn/content/commit/cc66520c973185b32319769333271680832a854e) (2026-09-29)
- [fix(css): outline contrast is governed by SC 1.4.11, not text contrast (#45769)](https://github.com/mdn/content/commit/4371d98674430c6693a5111df85438e7f5aa8fb7) (2026-09-29)
- [docs(css): align revert-rule keyword title (#45922)](https://github.com/mdn/content/commit/da614d19956cb816e3289721e079ded286c34a43) (2026-09-29)
- [Fix CSS code problems (#45865)](https://github.com/mdn/content/commit/b7e9f482c51817d3a885e26092f8219fd0d9d278) (2026-09-28)
- [Fix broken links (#45861)](https://github.com/mdn/content/commit/15e1155ab8a0587405601cc4753bb789cd6ac47c) (2026-09-28)
- [fix(css): update hyphenate-limit-chars values (#45079)](https://github.com/mdn/content/commit/367f942b096f97d4c3063e31a0dc5002736db81b) (2026-09-28)

## CSSWG Drafts — cambios en especificaciones
- [[filter-effects-2][editorial] Fixed markup error](https://github.com/w3c/csswg-drafts/commit/dddf78d1aec8935ae6fdb836e38459142e58dc59) (2026-10-02)
- [[css-syntax-3][editorial] Back to ED](https://github.com/w3c/csswg-drafts/commit/d06dc03e286cadddd43e524a7d2edad62d6a225a) (2026-10-01)
- [[css-scroll-anchoring-1][editorial] Fixed heading closing tag](https://github.com/w3c/csswg-drafts/commit/f505fd10877a9c915b5d4a4028c2ad83c76d006f) (2026-09-30)
- [[css-color-4] Removed "If H is missing, a = b = 0" from LCH and Oklch conversion code, which hindered round-tripping. Fix #14530](https://github.com/w3c/csswg-drafts/commit/9c50d377bb4ccd9f9f513a352d84fa750e6f51b1) (2026-09-30)
- [Update CSS syntax level 3 spec](https://github.com/w3c/csswg-drafts/commit/897bfd4892fce26f3dc12fee9af103edfc179fee) (2026-09-30)
- [[css-syntax-3][editorial] Add WPT annotations](https://github.com/w3c/csswg-drafts/commit/4a29e09e9a2dbb09f505fbce7d145875ec25b1de) (2026-09-29)
- [[css-syntax-3][editorial] Add required link to implementation report](https://github.com/w3c/csswg-drafts/commit/29f1bc46c89b0fcee23a956f990e2ae4dd499e4e) (2026-09-29)
- [minor changes](https://github.com/w3c/csswg-drafts/commit/2d516d4e96718e36bb1f688ddfde3f58b487fdec) (2026-09-10)
- [apply minors](https://github.com/w3c/csswg-drafts/commit/9c3f60869c2ac4c29b28ed1208ce72cbbf4f30ae) (2026-09-09)
- [remove particular note](https://github.com/w3c/csswg-drafts/commit/dbe47b3f7b63f77430edb3dfefb3bd0f78bb882e) (2026-08-26)
- [Revert note change and add specific example *](https://github.com/w3c/csswg-drafts/commit/8a31421288e137435d0271c151fcadd851d6d134) (2026-08-10)
- [Add ::highlight(*)](https://github.com/w3c/csswg-drafts/commit/568abd3523753be7373a81a35fc0df3833f568ee) (2026-08-10)
- [[css-scroll-snap-1] Clarify writing mode resolution for scroll-snap-align](https://github.com/w3c/csswg-drafts/commit/efada14c30fe06f2382fd4c359360b11ce6007de) (2026-09-08)
- [[css-scroll-snap-1] Single axis scroll snap](https://github.com/w3c/csswg-drafts/commit/d603df842a61e072a11cf7847c54a7ff2d46262c) (2026-08-18)
- [[css-scroll-snap-1] Only scroll containers capture snap positions. #14445](https://github.com/w3c/csswg-drafts/commit/528b2e31b905ff8fd150ab8623a2b300503a2cca) (2026-09-28)
- [wording](https://github.com/w3c/csswg-drafts/commit/865f97aae477cf892c084cb1c735101fdd7ca28b) (2026-09-13)
- [tabs spaces 2](https://github.com/w3c/csswg-drafts/commit/af8f28fb7f421ac345ae19247bc15ba74254a29d) (2026-09-13)
- [tabs spaces](https://github.com/w3c/csswg-drafts/commit/00e172809a6714918ce47ef491e46f8a62e1b3f0) (2026-09-13)
- [and the text changes](https://github.com/w3c/csswg-drafts/commit/ff5c2295efcbe4b9fd56d0530847bcd6208ce4cc) (2026-09-13)
- [fixes from review](https://github.com/w3c/csswg-drafts/commit/46a35a2cdcf3a29655a8d21027cf7ad141404540) (2026-09-13)
- [Apply suggestion from @JoshTumath](https://github.com/w3c/csswg-drafts/commit/1d0d5efcdb167baa6be4d5c9b203db55993d5589) (2026-08-30)
- [[css-fonts-5] Add more meta text scale examples](https://github.com/w3c/csswg-drafts/commit/b78b59c1f26aedc46499c756465b6b234ad0fed7) (2026-06-05)

---

# Vigilancia semanal de CSS — 2026-10-12

## MDN Web Docs — cambios en la referencia de CSS
- [fix: resolve weekly spelling check findings (#46105)](https://github.com/mdn/content/commit/1a2a5b56a689b441ebf3be91b90f15746c5a5a01) (2026-10-12)
- [fix(css): remove irrelevant <p> tag from background example (#46101)](https://github.com/mdn/content/commit/8c21ceeff860d7b9f64b177115e3897543e7fcab) (2026-10-11)
- [Remove duplicate entry (#46097)](https://github.com/mdn/content/commit/d00cd7171957c1510c2e7ff855196df01530a09c) (2026-10-11)
- [Synchronize with BCD v8.1.5 (#46068)](https://github.com/mdn/content/commit/74b73e8310d2ecfecd3e4a2aa21e5b54f43d7387) (2026-10-09)
- [Out-of-gamut origin colors are not special in relative colors (#45609)](https://github.com/mdn/content/commit/d9b5b8a024347a17498356d6b7825cc4ff96d693) (2026-10-08)
- [Fix unbalanced and stray quotation marks (#46047)](https://github.com/mdn/content/commit/f4174abd45aefde55b6d45144c57ec3c2dc037a1) (2026-10-08)
- [Fix markup typos and words repeated after link text (#46046)](https://github.com/mdn/content/commit/977386fc14a76dec21374aef1e0571900b28dab4) (2026-10-08)
- [Fix typos in glossary, writing guidelines, security, and other docs (#46043)](https://github.com/mdn/content/commit/c44003c788a907ef19e0d766e98f29ffca5b6798) (2026-10-08)
- [Missing @supports (#46016)](https://github.com/mdn/content/commit/d3a0fd9820ca27a3f17642841af8426735cb4ec3) (2026-10-08)
- [Synchronize with BCD v8.1.4 (#46032)](https://github.com/mdn/content/commit/4c62538fb3d6e71c1d8c380b1ff752cdfd545a12) (2026-10-08)
- [New page: rule-overlap (#45041)](https://github.com/mdn/content/commit/0cc2d00775016fc61ae0ac1256d65ed1b56a193a) (2026-10-07)
- [Fix typos in CSS docs: unbalanced parentheses, its/it's, affect/effect (#45998)](https://github.com/mdn/content/commit/d78544a841b0e266a6efc169c044573f5e0b4e7d) (2026-10-07)
- [Synchronize with BCD v8.1.3 (#45842)](https://github.com/mdn/content/commit/bf7ff749b987d530e9a6c07f23ac66f94d968e57) (2026-10-07)
- [CSS fixes: example sub headers and try-it name (#45987)](https://github.com/mdn/content/commit/5fd3b03e9ad1ee4e8bc64d4f6888570690a7fbc8) (2026-10-06)
- [new pages: row- and column- rule-inset-junction (#45981)](https://github.com/mdn/content/commit/6602973eb32c6d871ea61b15079681875f4d9166) (2026-10-06)
- [docs(css): update random() to new random-key syntax (#45729)](https://github.com/mdn/content/commit/384b5a2cd42f6ed77add9a1bd96321468456a3cb) (2026-10-06)
- [fix: auto-cleanup by bot (#45989)](https://github.com/mdn/content/commit/892eb917bee599a9d6cae7d33ed783129dbb39b3) (2026-10-06)
- [Links: add links to newly published gap guide (#45982)](https://github.com/mdn/content/commit/04dfe418f2942ae739d41592c22fafa3679fc03c) (2026-10-05)

## CSSWG Drafts — cambios en especificaciones
- [[css-sizing-4] Oversight (#14579)](https://github.com/w3c/csswg-drafts/commit/50337328484f7fcdd9ab6fe9ded6011815b1707e) (2026-10-10)
- [[css-content-3][editorial] Add a small explanatory note about the predefined symbolics.](https://github.com/w3c/csswg-drafts/commit/4f200bd6e3bd48ea9fb923b4f98f92a9bbfbb04c) (2026-10-09)
- [[css-syntax] Add 'parse/consume a style attribute', with the correct style attribute parsing behavior. I can't actually merge it with 'block's contents', unfortunately. #11113](https://github.com/w3c/csswg-drafts/commit/64e5504c81d5292a6df2c27391f2afa75cd076d7) (2026-10-09)
- [[css-syntax-3][editorial] Leave myself a comment reminder of why I did this, since I just ran into it and wondered about it.](https://github.com/w3c/csswg-drafts/commit/71abd40e402b537128e0dc24e5111865e35e94c3) (2026-10-09)
- [[css-syntax-3][editorial] Remove extraneous metadata](https://github.com/w3c/csswg-drafts/commit/5eb82c8633388f79eaa6b8bdbc72375b1dfd5326) (2026-10-09)
- [[animation-triggers-1] Oversight (#14581)](https://github.com/w3c/csswg-drafts/commit/722481545a08478c5a33b2f3d82db4d539e1c1a9) (2026-10-09)
- [[css-color-4] Don't export EdgeSeeker helper dfns](https://github.com/w3c/csswg-drafts/commit/3cfa13e88561688b47392ab3ee171fbb8d76d949) (2026-10-09)
- [[css-color-4] Rename EdgeSeeker arc intersection algorithm](https://github.com/w3c/csswg-drafts/commit/46bb3ba0cd22fbae464d1b77de5df554cfd0c304) (2026-10-09)
- [[css-color-4] Restrict EdgeSeeker to RGB spaces with non-imaginary primaries](https://github.com/w3c/csswg-drafts/commit/9a923136e6543b2c4d70c8676c9f30133984a4b4) (2026-10-09)
- [[css-color-4] Close both cusp and curve lists in EdgeSeeker LUT](https://github.com/w3c/csswg-drafts/commit/c9cdd4a8563f5690938f6ea86d65f878625cfaac) (2026-10-09)
- [[css-color-4] Remove hue folds when building EdgeSeeker LUT](https://github.com/w3c/csswg-drafts/commit/5e7e5034f3b25d452348e16aeb3929e87e4df05f) (2026-10-09)
- [[css-color-4] Numerically stable arc intersection in EdgeSeeker pseudocode](https://github.com/w3c/csswg-drafts/commit/58408a4ab588b11ade269a90e7d126fde3a8630e) (2026-10-09)
- [[css-color-4] Only gamut-map out of gamut colors, in EdgeSeeker GMA](https://github.com/w3c/csswg-drafts/commit/536e7ec9b3c9945f344d2eda6ba0ffcc93773811) (2026-09-28)
- [[css-color-4] Correct EdgeSeeker pseudocode](https://github.com/w3c/csswg-drafts/commit/778ad60bae76b750fdc96551f0410d72fcb3f9b9) (2026-09-02)
- [[css-color-4] Add sample pseudocode for the EdgeSeeker gamut mapping algorithm](https://github.com/w3c/csswg-drafts/commit/6fa56e0b1c8b10ff9c57139725483af463723889) (2026-09-01)
- [Fix typos in trigger name/instance references (#14580)](https://github.com/w3c/csswg-drafts/commit/8084ba513135d2fafb131cd6aa6573b85d5b4961) (2026-10-09)
- [[animation-triggers-1] Introduce initial proper definition for supported event-function values (#14515)](https://github.com/w3c/csswg-drafts/commit/1e92195790a270406629b3bfa82603d6ffe02ea7) (2026-10-09)
- [Animation triggers range shorthand (#14524)](https://github.com/w3c/csswg-drafts/commit/b4b69f6c68e8144ef502ddf3c649033a8c8fb0d4) (2026-10-09)
- [Format class=all-media](https://github.com/w3c/csswg-drafts/commit/58354dac99cc8783a9b7b28957ece56bb48579eb) (2026-10-09)
- [[css-content-3] Mark invalid image handling as an issue #2832 #218](https://github.com/w3c/csswg-drafts/commit/cf0ff3c38df1c424162e1afc11c9bfd5cefc0ac5) (2026-10-09)
- [[css-content-3][editorial] Cleanup 'content' definition](https://github.com/w3c/csswg-drafts/commit/2e64e7ce9e7360a2025dbc35249e281dd9512083) (2026-10-09)
- [[css-counter-styles-3][editorial] Improve prose around <counter-style-name>](https://github.com/w3c/csswg-drafts/commit/a8a6c9b212fd3a1256d8e89d42cd8211f60a9d77) (2026-10-08)
- [[css-counter-styles-3] Make UA-drawn symbol exception compatible with 'content'](https://github.com/w3c/csswg-drafts/commit/d8fdab81ac7ca1cdcaf431b434d3e2901a5ba81a) (2026-10-08)
- [[css-counter-styles-3][css-content-3] Move predefined symbolic counter styles production to css-counter-styles](https://github.com/w3c/csswg-drafts/commit/26ec9eae5a9c933aa48963315bb7ce26d5435861) (2026-10-08)
- [[css-content-3][editorial] Cleanup](https://github.com/w3c/csswg-drafts/commit/b63714cce17fc1c0a5fbc2ff958554c9ba4c256e) (2026-10-08)

---

# Vigilancia semanal de CSS — 2026-10-19

## MDN Web Docs — cambios en la referencia de CSS
- [Delete fallback instructions for :focus-visible (#46172)](https://github.com/mdn/content/commit/c6309d2f8bbdaf08095d8c2cc8bb9c16b6a94acc) (2026-10-16)
- [New guides: defining CSS rules (#46121)](https://github.com/mdn/content/commit/f641d1e7c63d8300c9ff1c6a24158a80e1f24ab0) (2026-10-16)
- [Refactor CSS counter guide (#45481)](https://github.com/mdn/content/commit/f60b6627900af0ba2132de74c77829fa6c189b57) (2026-10-15)
- [Make sure forms in live samples don't submit (API/CSS) (#45920)](https://github.com/mdn/content/commit/bf3b0f3217d5d5a6957e9e17f863ece19d939d20) (2026-10-14)
- [Added `overscroll-behavior: chain;` to shorthand and longhand properties (#45834)](https://github.com/mdn/content/commit/151d527b2d48812d732cb4f3fdffa0737682e684) (2026-10-13)
- [Revise scrollbar colors in CSS guide (#46113)](https://github.com/mdn/content/commit/553d17671f5fec31365fedfaad8e5343d14c0bd8) (2026-10-13)
- [Fix typo in image() page: spacial -> spatial (#46116)](https://github.com/mdn/content/commit/3a4e7cc6b2104a8b8e64bfece1924ef065328784) (2026-10-12)

## CSSWG Drafts — cambios en especificaciones
- [[css-contain-2] Define skipped media playback behavior (#6468)](https://github.com/w3c/csswg-drafts/commit/40527902c4d0840cdb7a808c8cd42302be1c3bc8) (2026-10-15)
- [[css-syntax-3][editorial] Removed old Changes section, started new one for the Oct 1 2026 draft](https://github.com/w3c/csswg-drafts/commit/7b4c69ecaf9289d1bd5455d6bea10eec0b4a4399) (2026-10-16)
- [[css-syntax-3] Removing lingering reference to 'parse a block's contents'.](https://github.com/w3c/csswg-drafts/commit/9d0bb83d67f8d74f0891b9cae2991195e7a3d1bf) (2026-10-16)
- [Update Overview.bs](https://github.com/w3c/csswg-drafts/commit/b10bc5fa24328f3ac8290ce0e89c2ac961bc4b50) (2026-10-16)
- [Apply suggestion from @tabatkins](https://github.com/w3c/csswg-drafts/commit/c5a48cf6164d007177d07e4afdcfa01ca8d16b9c) (2026-10-16)
- [Apply suggestion from @tabatkins](https://github.com/w3c/csswg-drafts/commit/6e2f4f772d91fcbb54a6e9c63a764f6304d572df) (2026-10-16)
- [Apply suggestion from @tabatkins](https://github.com/w3c/csswg-drafts/commit/ae27e63e5c9f03060bc7d6667b85348d0732fbd3) (2026-10-16)
- [[mediaqueries-5] Add application display-mode and allow concurrent matches](https://github.com/w3c/csswg-drafts/commit/070e0210db0076255d8ceb31a4ceda7ecb57dd2e) (2026-10-09)
- [[css-fonts-4] Further clarify that kerning is for proportional glyphs only #6723](https://github.com/w3c/csswg-drafts/commit/a17071ddd3a207698d6b5625234a71268a008c13) (2026-10-16)
- [[css-fonts-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/765841bcacb2e85a6692230f742ea55f00d4dd08) (2026-10-16)
- [[css-fonts-4] Clarified that kerning applies to proportionally-spaced glyphs only. Removed inaccurate claim that OpenType encourages that kerning be on by default. #6723](https://github.com/w3c/csswg-drafts/commit/b1af0bd2f2d02dc19da3cbb584f3a7fa2dc0d83c) (2026-10-16)
- [[animation-triggers][editorial] Back to ED](https://github.com/w3c/csswg-drafts/commit/4ec52dfa91903ffabe6972a10e723607d587dd85) (2026-10-16)
- [[animation-triggers] Link fix](https://github.com/w3c/csswg-drafts/commit/480dcbee85e1396d9995bfd9fb7f7c591e69484b) (2026-10-16)
- [[animation-triggers][editorial] Fixes for FPWD](https://github.com/w3c/csswg-drafts/commit/bb0aaedc7bcf2ee59a732a2d9689ccbbccb566be) (2026-10-15)
- [[css-images-5][editorial] Fix typo in explainer](https://github.com/w3c/csswg-drafts/commit/52e9ad7ad07fe980851cd261d892c90b3171119a) (2026-10-16)
- [[css-overflow] test coverage update](https://github.com/w3c/csswg-drafts/commit/4efceeb3cef5150cf3bf6909aa300b4194ac3872) (2026-10-16)
- [[css-images-5] Add Josh Tumath as editor](https://github.com/w3c/csswg-drafts/commit/11d28b47ff480e10f6935b6d4dd3974e3297f1c5) (2026-10-15)
- [[animation-triggers-1] Set correct namespace for definitions](https://github.com/w3c/csswg-drafts/commit/90e797a41356bab0dc637931238f52c2e31302ca) (2026-10-14)
- [[css-pseudo-4][editorial] Restore accidentally-deleted chapter.](https://github.com/w3c/csswg-drafts/commit/a0d60921d33164a0b749ff71f40e91935fa96725) (2026-10-15)
- [[css-mixins-1] Make @layer invalid within a mixin body. #12417](https://github.com/w3c/csswg-drafts/commit/163773201e9f99a3a327357af45499938ff0c74d) (2026-09-14)
- [[css-pseudo-4] Whoops, add missing image](https://github.com/w3c/csswg-drafts/commit/6e477b9d3d4759f4c8853685fa1fe55c0f0f3a7e) (2026-10-15)
- [[css-pseudo-4][css-ui-4][selectors-5] Tweaks around 'interest' to adopt a little more of the definitions into CSS. #12347](https://github.com/w3c/csswg-drafts/commit/247bc6b2f2fb8098aa27654316e2a2e968ee74bb) (2026-10-15)
- [[css-overflow] Update test coverage](https://github.com/w3c/csswg-drafts/commit/f84599e9b42cb5b159ba5ca08cc9fdcc5f829145) (2026-10-15)
- [[css-overflow] Clarify effect of visual supporession on baselines (#14609)](https://github.com/w3c/csswg-drafts/commit/26180f5edc418eb3555c1d1299214747480ce15e) (2026-10-15)
- [[css-borders-4] Fix corner-shape || border-radius order to match resolution in #11623 (#14607)](https://github.com/w3c/csswg-drafts/commit/9defc4a4a33dfec989a2180c1aedaf8177205a0c) (2026-10-15)

---

# Vigilancia semanal de CSS — 2026-10-26

## MDN Web Docs — cambios en la referencia de CSS
- [Fix numbers of `<rect>` elements in examples (#46256)](https://github.com/mdn/content/commit/b94f607de0017642074f3466e20cbd9017a1b150) (2026-10-25)
- [Synchronize with BCD v8.1.7 (#46245)](https://github.com/mdn/content/commit/85577061e99da7082b48263fa19f9b1ef4187eda) (2026-10-23)
- [Fix broken example on `animation-range-end` page (#46195)](https://github.com/mdn/content/commit/3144662126702b3473a0c9537c5ec8ff61457ff5) (2026-10-22)
- [chore(attachments): compress images flagged by sharp-based filecheck (#46004)](https://github.com/mdn/content/commit/16c47861d766f442b9f2bffc40c02ef64ae3b545) (2026-10-22)
- [Fix spec URL for :local-link selector (#46170)](https://github.com/mdn/content/commit/e59d26003fa9f0a91ae316fad08c5977cf69908b) (2026-10-22)
- [Fix links to broken website (#46221)](https://github.com/mdn/content/commit/b25798255cfb773885c94557b74179400ac7153d) (2026-10-21)
- [Document that `font-family: cursive` is Comic Sans MS on Windows (#45851)](https://github.com/mdn/content/commit/e7ee9edb037573b84aca121a0bce4f3f700f3fa3) (2026-10-21)
- [Update reset and position-anchor:auto information relating to implicit anchor association (#45550)](https://github.com/mdn/content/commit/93149226b6b94a770731d262508f5c4aa10bcbed) (2026-10-20)
- [fix: use shared font assets in examples (#46215)](https://github.com/mdn/content/commit/72af34c38ae0d97bc3c9bde4998d538bcc56634a) (2026-10-20)
- [docs(css): clarify filter value clamping (#46182)](https://github.com/mdn/content/commit/cff28ac91efd68d0809779c81902bd080f614a1d) (2026-10-20)

## CSSWG Drafts — cambios en especificaciones
- [[css-color-5] fix links to `none` (#14659)](https://github.com/w3c/csswg-drafts/commit/001f0eff431c5fa4df0a362d095df4da029f61c4) (2026-10-26)
- [[css-color-5][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/be84fe9ea0871e580eb1e4b6e90dacc8e9ea88f3) (2026-10-26)
- [[css-color-5] Clarify channel keywords with "none" in math expressions #10280](https://github.com/w3c/csswg-drafts/commit/7d677b2f04a68fb1795dc3a92f36d57fdb427bbc) (2026-10-26)
- [Remove a duplicated that in the empty pseudo-class note](https://github.com/w3c/csswg-drafts/commit/40f6168f570d4a26083c497c3874bef8490471f3) (2026-10-26)
- [Fix the spelling of non-noticeable](https://github.com/w3c/csswg-drafts/commit/d34546cd4df029f873a23a37a0e1941bd18b13ae) (2026-10-26)
- [Remove the duplicated is in the JND description](https://github.com/w3c/csswg-drafts/commit/bae8a39e419454cb27dd06e77323de466f81a2df) (2026-10-26)
- [Fix the missing parenthesis in the PQ decoding example](https://github.com/w3c/csswg-drafts/commit/038b8654d252dd7e240ffcf7ffe7eaa88998d3ee) (2026-10-26)
- [Define the inverse PQ exponent in Jzazbz_to_LMS](https://github.com/w3c/csswg-drafts/commit/d6ef4eb827b60468a3f477d033540b2f1cb7052c) (2026-10-26)
- [Correct matrix multiplication order in Jzazbz inverse conversions](https://github.com/w3c/csswg-drafts/commit/ba82c73b56ae1de70a35b5d108658470dda35e51) (2026-10-26)
- [[css-color] fix typos and update examples](https://github.com/w3c/csswg-drafts/commit/2205cd97a8c41bcd5cdfe54032e00f270c3cf7e8) (2026-10-26)
- [[css-images-5][editorial] Update Josh Tumath contact URL](https://github.com/w3c/csswg-drafts/commit/e1bd39185acd650512f82e1eeb7b94da21b686c7) (2026-10-23)
- [[css-fonts-4] Normatively state the dependency on palt for kerning #6723](https://github.com/w3c/csswg-drafts/commit/a1dd3973e461e13cfe2d56a3513948882e595034) (2026-10-22)
- [[css-color-4][editorial] Start on explainer for TAG review](https://github.com/w3c/csswg-drafts/commit/3a7b0fbdae9da8c4f86fcc32b57fb32e5dbe75a7) (2026-10-22)
- [[css-font-loading-3] More fixes to 11aef64584da64cd350bd221fc598adf6ec40894](https://github.com/w3c/csswg-drafts/commit/dba3578b7ac1bbd53bea5541b0574ff77c071281) (2026-10-22)
- [[css-font-loading-3] Fix the IDL broken in 11aef64584da64cd350bd221fc598adf6ec40894](https://github.com/w3c/csswg-drafts/commit/79059f56c6c50a836689ea418f932b1b704140e9) (2026-10-22)
- [[mediaqueries-5] Let browser match when the browser display mode is in use #14125](https://github.com/w3c/csswg-drafts/commit/bfd43540f322166435c45432c7564b2f4da14acb) (2026-10-19)
- [[css-egg-1][editorial] Corrected count of random value units](https://github.com/w3c/csswg-drafts/commit/87bb2a43c1050ea6be46084b476993c6038e684a) (2026-10-22)
- [[css-align-3][css-grid-3] Define flow-start/end alignment aliases (#14052) (#14539)](https://github.com/w3c/csswg-drafts/commit/3110cd02e77fa9e3869e433e1d40f615b6e611e4) (2026-10-21)
- [[css-image-animation-1][editorial] Update changes, also test auto-publish](https://github.com/w3c/csswg-drafts/commit/981db3b2ca7ebd2bbfcf11a33f9967f20b333260) (2026-10-21)
- [set css-image-animation-1 to autopublish](https://github.com/w3c/csswg-drafts/commit/3eaa77879a6267f1eb9737cd8e051f81f921f427) (2026-10-21)
- [[css-masking-1] Clarify how clipping and masking respond to fragmentation](https://github.com/w3c/csswg-drafts/commit/0c7a1a2a51398cada2b93dd243c27bbac73ce3ac) (2026-08-18)
- [[css-content-3] Fix missed rename](https://github.com/w3c/csswg-drafts/commit/687801bb221d2d31c2f473f86c15b388be9b2f5f) (2026-10-21)
- [[css-color-5] <alpha> is required in alpha() #14070](https://github.com/w3c/csswg-drafts/commit/b186fae25203333688daa3e502eebe6b2aa608dc) (2026-08-19)
- [[css-values-4][editorial] Separate ambiguous "and"/"or" with a comma](https://github.com/w3c/csswg-drafts/commit/f43d8bfcfdfd073cdf6d87f626a6831e1507dc8a) (2026-08-24)
- [[selectors-5] Add grammar of class prefix selector](https://github.com/w3c/csswg-drafts/commit/37db3e68240671854dab8ff8f4ad641c8e958f5a) (2026-08-27)

---

# Vigilancia semanal de CSS — 2026-11-02

## MDN Web Docs — cambios en la referencia de CSS
- [Explain the typographic rationale for text-autospace (#46251)](https://github.com/mdn/content/commit/c91282d3f1f546ba4bc98a107ef97ce298846a91) (2026-10-28)
- [Fix a typo: `link-parameters` is a property, not a function (#46258)](https://github.com/mdn/content/commit/5738cef418354ffa76a451281312fec98a7aad63) (2026-10-28)
- [Fix typos (#46318)](https://github.com/mdn/content/commit/a4ff34eef85ccb654c5c3af7974caba396e8adcf) (2026-10-28)

## CSSWG Drafts — cambios en especificaciones
- [[css-color-4][editorial] Add alt text to diagram.](https://github.com/w3c/csswg-drafts/commit/ef54980c5b429353f4d9946c7be475275ee29df5) (2026-11-02)
- [[css-color-4] Demonstrated how interpolation can produce out of gamut colors](https://github.com/w3c/csswg-drafts/commit/a26d67b414724bf8c1d8b27d1834aa9dd8be9aad) (2026-11-02)
- [[css-color-4][editorial] Add diagram showing how interpolation in a polar space can produce out of gamut colors, even if the start and end colors are in gamut](https://github.com/w3c/csswg-drafts/commit/28e1377a3b19b7ac7a284dbf37e02662324b282c) (2026-11-02)
- [[css-images-4] Reference css-color-4 for color interpolation and for interpolation color space](https://github.com/w3c/csswg-drafts/commit/4b2261c0b00b31517c6779865c6cabe3ab45f0b6) (2026-11-02)
- [[css-fonts-4] Define font feature value serialization](https://github.com/w3c/csswg-drafts/commit/bfd05e08ef767df66285fb63b8a7dc7d1dde47f9) (2026-10-26)
- [Fix atttribute typo in examples for <meta name=color-scheme>](https://github.com/w3c/csswg-drafts/commit/fc3afa7b2f8ae4efe724da7f88f42b00499ce94c) (2026-10-30)
- [guard against a few more edge cases](https://github.com/w3c/csswg-drafts/commit/1cf991828d3168a30947772fbdfaee0c4b44a96e) (2026-10-31)
- [add anchor clamp](https://github.com/w3c/csswg-drafts/commit/de8437bf9c2300c3ecd4cfdd4f8f0b89c199ea8e) (2026-10-31)
- [[css-color-4] adjust raytracing algorithm to account for some edge cases](https://github.com/w3c/csswg-drafts/commit/16d99fc592289bc1db2272ad057733afdadc6c35) (2026-10-31)
- [[css-color-4][editorial] remove obsolete commented-out geometric GMA #7653](https://github.com/w3c/csswg-drafts/commit/2cc20d2a6468b710f240c26288bec8465748107e) (2026-10-29)
- [[css-color-4] Use epsilon in rgb to hsl sample code #14531](https://github.com/w3c/csswg-drafts/commit/42d4d796584b070a7e68935eed58831e28bfe469) (2026-10-29)
- [[css-color] fix typos (#14682)](https://github.com/w3c/csswg-drafts/commit/f7a812d7ef31d9c80ccb598dc0a0fa28423a8f85) (2026-10-29)
- [[css-counter-styles-3][editorial] fix biblio ref](https://github.com/w3c/csswg-drafts/commit/700ba7b5e6ea39623b68a2a0575c2bb89c640d54) (2026-10-27)
- [[css-counter-styles-3] Add nko-ordinal. #8988](https://github.com/w3c/csswg-drafts/commit/674d876257873dddad2648315e32b2e5bcc789ac) (2026-10-27)
- [[css-counter-styles-3] Drop the -informal suffixes (and -formal from korean-hangul), leaving the old values as aliases. #12312](https://github.com/w3c/csswg-drafts/commit/10ae270718401a8daf9dc02def5a8e065744d2ad) (2026-10-27)
- [[css-sizing-4][css-values-5][editorial] Updated Changes](https://github.com/w3c/csswg-drafts/commit/85dd3a951d5fee607215944ae51a91a45722c5a5) (2026-10-27)
- [[css-sizing-4][css-values-5] Move calc-size() and interpolate-size to Sizing 4. #14502](https://github.com/w3c/csswg-drafts/commit/ee30871a66d312e3ea0e1025f383cdca9cebd64a) (2026-10-27)
- [[css-color-4] Clarified setting "colorful" components to zero when changing a powerless hue component to a missing component, #14531](https://github.com/w3c/csswg-drafts/commit/1da0d9fb61d62f53e893b58f85bd109f0c8b9321) (2026-10-27)
- [[css-color-4] Add sample JavaScript for powerless to missing handling (#14674)](https://github.com/w3c/csswg-drafts/commit/81ee91c4c8f5d193837cb9bd738e08ad4a1f2fb6) (2026-10-27)
- [[css-conditional-5] Add `matchContainer()` and `ContainerQueryList` interface (#13551)](https://github.com/w3c/csswg-drafts/commit/e405e564cc5f24474ce271520300eb33c8421522) (2026-10-27)
- [[css-text-4][editorial] Changes section #13789](https://github.com/w3c/csswg-drafts/commit/33d168d9c3bfd7bda4babaa208edfd13c82fbb52) (2026-10-26)
- [[css-text-4] Add back full value space of text-spacing-trim #13789](https://github.com/w3c/csswg-drafts/commit/6dbb905c3fb7f72fdd981a56761ff0e8397dd3a2) (2026-10-26)
- [[css-text-4] Clarify text-spacing: insert | replace #13774](https://github.com/w3c/csswg-drafts/commit/06088e7d636d2d5399c93a723d6783ba7fa71754) (2026-10-26)

---

# Vigilancia semanal de CSS — 2026-11-09

## MDN Web Docs — cambios en la referencia de CSS
- [chore: fix content issues (#46385)](https://github.com/mdn/content/commit/2a563c927890794b513523649ccfbbe48d336465) (2026-11-05)
- [Clarify the role of flex formatting contexts (#46317)](https://github.com/mdn/content/commit/6cc5111618cee56a288f3c4354acd2330f893434) (2026-11-05)
- [New pages: row and column junction start and end (#45978)](https://github.com/mdn/content/commit/068c46001316cf268128ab7a26b33fd5705cde1b) (2026-11-04)
- [Unify page structures for filter-function pages (#43581)](https://github.com/mdn/content/commit/35b1d907e22f58fcd01fc5d3d22f1e73089c7f3d) (2026-11-03)
- [Fix weekly spelling 46350 (#46354)](https://github.com/mdn/content/commit/05b21c9303964f221febe77f053e5636f230afe9) (2026-11-03)
- [Document FontFace.sizeAdjust and its constructor option (#46210)](https://github.com/mdn/content/commit/106f215d6fb32a7ee0afe09f01a82323d39cd1f0) (2026-11-03)

## CSSWG Drafts — cambios en especificaciones
- [Fix the changelog link to PR 14388](https://github.com/w3c/csswg-drafts/commit/b6771fb696ca00cc4083643b6995261db6341eab) (2026-11-07)
- [Fix links to deferred Selectors Level 5 features](https://github.com/w3c/csswg-drafts/commit/5b65dd3a82c1019dca6158823e995a52d1d4204a) (2026-11-07)
- [[css-values-5] Update Changes list](https://github.com/w3c/csswg-drafts/commit/2da1cb17a43306d3ef80d09d328883c71cdb54b2) (2026-11-06)
- [[css-gaps-1] Define gap segments (#14637)](https://github.com/w3c/csswg-drafts/commit/7043197887aebbc55fc967ad6de7f563609ba9c7) (2026-11-06)
- [[cssom-view-1] Give "determine the device pixel ratio" a Document parameter (#14724)](https://github.com/w3c/csswg-drafts/commit/3bec259fec908ba09b53a3a14bc6af734d245106) (2026-11-05)
- [[css-mixins-1] Empty args are allowed and trimmed, final trailing comma is like JS. #14370](https://github.com/w3c/csswg-drafts/commit/909869d6b501d19e4bf632e458848f3c81af425f) (2026-11-04)
- [[css-mixins-1][editorial] Add a non-normative section describing how initial/inherit work.](https://github.com/w3c/csswg-drafts/commit/bd31cb0f8e00ddde77b3c1eba58a9b92b8c4f5d5) (2026-11-04)
- [[css-mixins-1] No, 'result' *does* have a type, silly, it's the return type like the resolve algo says.](https://github.com/w3c/csswg-drafts/commit/d069cab7faf6cfa8a181203a46fe6ce85563df5b) (2026-11-04)
- [[css-fonts-4][editorial] Update acknowledgments](https://github.com/w3c/csswg-drafts/commit/0646795e93cee4741804ca23625a675c731711e6) (2026-11-04)
- [[css-fonts-4] Added explicit algorithms for both horizontal and vertical kerning, defining which combinations of features to use #6723](https://github.com/w3c/csswg-drafts/commit/0a718ceea22e91739dc309b8a2548ee4804110cf) (2026-11-04)
- [[css-fonts-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/671b3c11a3ffb730ba870978e3f5f704409bdaaf) (2026-11-04)
- [[css-mixins-1][editorial] Export a few terms](https://github.com/w3c/csswg-drafts/commit/b08eb9fa2c31e12086adfda02e06dc195b9080e3) (2026-11-04)
- [[css-fonts-5][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/307cfbb220ae3893d4d7b3b7f639a1c726de6e3c) (2026-11-04)
- [[mediaqueries-5] Add prefers-bold-text media feature](https://github.com/w3c/csswg-drafts/commit/b59a950b901c046422d3eca362a325133a82e7bf) (2026-11-04)
- [Correct where the text-scale meta element belongs](https://github.com/w3c/csswg-drafts/commit/a3e7fce3510dbffd4cc39c8358597824c4de5e09) (2026-11-04)
- [[css-mixins-1] Add the ability to put @property inside of @private. #14442](https://github.com/w3c/csswg-drafts/commit/5df2d97275eb118fb96be4f8444a5bddd509e2ab) (2026-11-03)
- [[css-env-1] Remove out-of-date issue; env() timing is well-defined and well-established now.](https://github.com/w3c/csswg-drafts/commit/855da9c71987cc35cad81398a86066d2b5c63982) (2026-11-03)
- [[css-env-1] Remove out-of-date issue; env() timing is well-defined and well-established now.](https://github.com/w3c/csswg-drafts/commit/d96f446537800c33777eac39a983b280600eec66) (2026-11-03)
- [[css-env-1][editorial] Remove near-duplicated text accidentally left in.](https://github.com/w3c/csswg-drafts/commit/ee2469ca7ef7cbc78dd350eb21d2f3761097016c) (2026-11-03)
- [[css-env-1] Move around the section on custom envs, and mention link params.](https://github.com/w3c/csswg-drafts/commit/c1d78c4b65c73552b7766ff87f4e39a56cf987ea) (2026-11-03)
- [[css-env-1][css-link-params-1] Pass color/accent-color as env() and a UA rule on the root. #14447](https://github.com/w3c/csswg-drafts/commit/f6a994be84d4df01b0c9cb77225ca11f1b131dde) (2026-11-03)
- [[css-link-params-1][editorial] add big text](https://github.com/w3c/csswg-drafts/commit/e83f3065e4443ea48b195e488017a6ad67f226e9) (2026-11-03)
- [[css-link-params] Per WG resolution, use a : between name and value in param() #14275](https://github.com/w3c/csswg-drafts/commit/636a76a25e992170038bbdcc032cc8f24519e991) (2026-11-03)
- [[css-images-5][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/62bb0ae2a29c486e7d5f8647c2c54d33997e9ec3) (2026-11-03)
- [[css-color-4][editorial] Update changes, fix html validity](https://github.com/w3c/csswg-drafts/commit/787c23481a03c20a159a83e85e865fe569f2ba76) (2026-11-03)

---

# Vigilancia semanal de CSS — 2026-11-16

## MDN Web Docs — cambios en la referencia de CSS
- [Clarify user-defined nature of `<dashed-ident>`s (#46205)](https://github.com/mdn/content/commit/74f6e26e70721281aeb500ba4f8c1f06f20b0100) (2026-11-16)
- [Move Accessibility before Formal definition on CSS shorthand property pages (#46540)](https://github.com/mdn/content/commit/0e4db835c8abee4ec3813eb29414edd1189d463c) (2026-11-16)
- [docs(css): add an Accessibility section to outline-offset (#45770)](https://github.com/mdn/content/commit/f382f345d642cdf970530cf1db6bde8c4da33398) (2026-11-16)
- [replace element-shared with element-scoped (#46525)](https://github.com/mdn/content/commit/bbab8819f2226fc65cd5f38112856e0dc8010471) (2026-11-15)
- [Synchronize with BCD v8.1.9 (#46501)](https://github.com/mdn/content/commit/25abd448c8a088e9f333360dea0adbe8143e6b86) (2026-11-13)
- [Remove some typography CSS properties from the non-supported list (#46512)](https://github.com/mdn/content/commit/92395f809c3067b56ef5ea031faf864cdaee1c55) (2026-11-13)
- [Reorder sections on CSS function pages (#46485)](https://github.com/mdn/content/commit/5cea7df435db1905b06d693b0192ef1e2166d6a7) (2026-11-12)
- [Fix live sample code block order in web API pages (#46452)](https://github.com/mdn/content/commit/7484d45816002fbf082a59c5d95c38a1eb2b2e4b) (2026-11-12)
- [Remove the SVGAnimateColorElement page (#46473)](https://github.com/mdn/content/commit/bf9b4bff68f6fb57e1184f196792029a1f8b0739) (2026-11-11)
- [Fix heading sequence in css-property pages (#46447)](https://github.com/mdn/content/commit/c4e64810ce10fb5cb1eebfcd8b6f526866fd0982) (2026-11-10)
- [Avoid EmbedLiveSample macro ID that doesn't refer to anything (#46445)](https://github.com/mdn/content/commit/7cabe7010a0ccfcf587ddac1571963eba102090d) (2026-11-10)
- [Fix a/an articles (#46446)](https://github.com/mdn/content/commit/edc9ab5479d1253d9edd93bfe90dd1d100605c26) (2026-11-10)
- [Fix heading sequence in css-type pages (#46443)](https://github.com/mdn/content/commit/bc838d9946a95b501a9ce3e522929eebcce7a3e5) (2026-11-10)
- [Fix heading sequence in css-pseudo-element pages (#46439)](https://github.com/mdn/content/commit/e8551ed116f8be8684765108079bed2c2f876132) (2026-11-10)
- [Fix heading sequence in css-pseudo-class pages (#46438)](https://github.com/mdn/content/commit/b4f42a2037bcb8f2daec61f6b3d92bfdd13e5386) (2026-11-10)
- [Fix: use US English spelling 'focused' and 'focusing' (#46442)](https://github.com/mdn/content/commit/47def3151aadab22b9438c2eedba276d51f65f25) (2026-11-10)

## CSSWG Drafts — cambios en especificaciones
- [Update css-image-animation-1/Overview.bs](https://github.com/w3c/csswg-drafts/commit/619152358258e8ba71d5d65c73ba0f4212352dcc) (2026-11-16)
- [Update Overview.bs](https://github.com/w3c/csswg-drafts/commit/fe7a22767bf9c109c80f0766e4b115efd2aef0f3) (2026-11-02)
- [[css-overflow-4] Use correct syntax for sub-type (#14813)](https://github.com/w3c/csswg-drafts/commit/518522946471180b10f0cf5efea36c308d1b5c1b) (2026-11-15)
- [[css-color-5] Scope the remaining relative color none references](https://github.com/w3c/csswg-drafts/commit/7844b41372beab3157f2ede1e8c2428867207907) (2026-11-09)
- [[css-color-5] Correct the grayscale result for blue](https://github.com/w3c/csswg-drafts/commit/7e94ebd42ae8857acef0ab73ddc398ca098f6fe4) (2026-11-14)
- [[css-gaps-1] Define rule visibility after grid-lanes alignment (#14489) (#14780)](https://github.com/w3c/csswg-drafts/commit/c94587b0bdafc5610c899bf5b079c50a547cb3a3) (2026-11-13)
- [[css-ui][editorial] Fix links to `outline-offset: inset`](https://github.com/w3c/csswg-drafts/commit/05c5157cdd01db73b14eb9ba5691a9a0c6ec5bb7) (2026-11-13)
- [[css-ui] Improve outline-offset section](https://github.com/w3c/csswg-drafts/commit/7fd9283d693fa288ccf5083064148f3c18b48ea0) (2026-11-13)
- [[css-ui] List out `outline-offset: inset` wpt](https://github.com/w3c/csswg-drafts/commit/b7dbabafb48fdd010d2e22de7373c09c4c0d60e2) (2026-11-13)
- [[css-ui] Add 'outline-offset: inset' (#14791)](https://github.com/w3c/csswg-drafts/commit/d0c2a611d6d9e244bd910ea655ae834b97abaedb) (2026-11-13)
- [[css-overflow-4] Update test coverage](https://github.com/w3c/csswg-drafts/commit/aace5c0a2537b618dbc49b03cc9886815388db3e) (2026-11-13)
- [[css-ui] Editorial: use better semantics in resize definition](https://github.com/w3c/csswg-drafts/commit/aada52dedb8d883ff64a542d929285702eb268c2) (2026-11-13)
- [[css-color-4][editorial] Use higher precision and direct, one-step conversion in "these are exactly equivalent" examples, #14765](https://github.com/w3c/csswg-drafts/commit/8e3693ea9baa53f5411eb18d3b18201e8c15fb14) (2026-11-12)
- [[css-color-hdr] Use higher precision in ICtCp examples, fix #14764](https://github.com/w3c/csswg-drafts/commit/0a6f41c908da155a643f6a4278b76b1ec3271e75) (2026-11-12)
- [[css-color-5][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/a7a5194860ce68405f875d004eb6c04480c95994) (2026-11-12)
- [[css-fonts-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/64c3a4cc5f045c089ce9f24897bc812abdf5dff0) (2026-11-12)
- [[css-color-5][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/033e24226d5173b9248a71467e93b25c829f7d45) (2026-11-12)
- [[css-color-4][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/a33dd512d6a5406438430a7ebaf7b3506b9a322e) (2026-11-12)
- [[css-color-4][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/5d772580599149c112e02248005d1973ccbfb927) (2026-11-12)
- [[css-color-4][editorial] wpt](https://github.com/w3c/csswg-drafts/commit/6c4213fa6f7737d6d6f1787a3f57f34f088fe150) (2026-11-12)
- [[css-color-4] Linked to CSS Values 3 for definition of syntactic whitespace, #14786](https://github.com/w3c/csswg-drafts/commit/9767e4baad9ad1f40d830f43687a2033326d811f) (2026-11-12)
- [[css-color-5] Fix CSS comments in relative Lab and LCH examples](https://github.com/w3c/csswg-drafts/commit/fc03e7255a9a3aba15687e14aeb68471a14dd575) (2026-11-10)
- [Use CSS comments in the selector namespace examples](https://github.com/w3c/csswg-drafts/commit/b406881c52cc85e2cbbd496cf8952acdcbb5884a) (2026-11-10)
- [[selectors-4] Fix the default namespace bibliography link](https://github.com/w3c/csswg-drafts/commit/f5b869482b4aba381fe707ae9a7486aca131da78) (2026-11-10)
- [[css-conditional-5] Remove naming issue label](https://github.com/w3c/csswg-drafts/commit/638558dec6de84269ab85a705d17643abe33dc9c) (2026-11-10)

---

# Vigilancia semanal de CSS — 2026-11-23

## MDN Web Docs — cambios en la referencia de CSS
- [Updated `margin-trim` property (#46568)](https://github.com/mdn/content/commit/d5815e4cd86d8e9b54a8b7518abf86cc01f46db2) (2026-11-23)
- [Add live example to <url> data type (#46596)](https://github.com/mdn/content/commit/37e65fd48969fe85f6a3be0ca203d97848019a35) (2026-11-23)
- [CSS: use {{CSSInfo}} for color-interpolation (#46572)](https://github.com/mdn/content/commit/3015b5592d84953a24676609c58bb756caea504f) (2026-11-23)
- [Add link to approaches to line breaking (#46248)](https://github.com/mdn/content/commit/5d36878cea385cee3a4823ffb00ba4cac04a5826) (2026-11-23)
- [Fix directional language in value description (#46500)](https://github.com/mdn/content/commit/cdbd60eab97b1958837806b059a920f6da2f4e78) (2026-11-23)
- [Fix the list of conditions in the animation accessibility notes (#46266)](https://github.com/mdn/content/commit/5d20ba73fde9de229a91dbdabe3be20966e95a65) (2026-11-19)
- [Add a radial-size and position example to `radial-gradient()` (#46453)](https://github.com/mdn/content/commit/249135e07efd741bcad5bac1af7f12ca0abc3b19) (2026-11-19)
- [Fix junction endpoints links on the row-rule-inset-junction pages (#46548)](https://github.com/mdn/content/commit/a8ef801e2065b729d1a227f2dbd44e46d2dd5c1b) (2026-11-17)
- [New guides: overview of all the gap properties (#45015)](https://github.com/mdn/content/commit/e57c161bccdd08db7e46922255e1dc3ea74058d4) (2026-11-17)
- [Fix invalid heading hierarchy (#46553)](https://github.com/mdn/content/commit/7d55f113b5a05afe6ada6bb9b76bd3b0458f077d) (2026-11-17)
- [Fix typos (#46543)](https://github.com/mdn/content/commit/e976b4bf6b9e0c68b4321904560df47804d8cc48) (2026-11-16)

## CSSWG Drafts — cambios en especificaciones
- [[css-spatial-1] Add portal-action: resize](https://github.com/w3c/csswg-drafts/commit/804b7b0055e80dfaba091e7f32a4bca303e569e3) (2026-11-20)
- [[css-spatial-1] Add security/privacy/a11y considerations section](https://github.com/w3c/csswg-drafts/commit/9195e3f1ff1165d9f60f8cac86711a9839898403) (2026-11-20)
- [[css-spatial-1] Fix interaction of position-area: origin and position-try](https://github.com/w3c/csswg-drafts/commit/328444151a63bf1c31228ec6d7ca354637d83ca0) (2026-11-20)
- [[css-spatial-1] Define position-context: anchor for cross-context anchoring](https://github.com/w3c/csswg-drafts/commit/0c8d7c5621f8b05c03d55e8c7bddbea91c716395) (2026-11-20)
- [[css-spatial-1] Define cross-context anchoring](https://github.com/w3c/csswg-drafts/commit/1995fb2a175fe1e49c67a9baa83c0cd66b2853d0) (2026-11-20)
- [[css-spatial-1][editorial] Wording tweaks](https://github.com/w3c/csswg-drafts/commit/b1379c9178e7f82f642ab0f63db4b80e1f9e0a81) (2026-11-20)
- [[all-css] Copy out the properties table to a separate doc](https://github.com/w3c/csswg-drafts/commit/699c444481f48549a3db19feadd95d9efa22a188) (2026-11-20)
- [[css-pseudo-4] Clarify ::scroll-button argument for CSSPseudoElement.selectorText (#14730)](https://github.com/w3c/csswg-drafts/commit/2aa1166724f746c6d5cdfaeb05579fef712b85ac) (2026-11-20)
- [[css-spatial-1] Switch @environment-map to prelude naming with dashed idents](https://github.com/w3c/csswg-drafts/commit/4c55c724066ae5761b07fbcf538300bd5b3f43a1) (2026-11-20)
- [[css-spatial-1] Update explainer links](https://github.com/w3c/csswg-drafts/commit/9418d2cec0b8c4ca38ec048402372b3d46505a19) (2026-11-20)
- [Check the Float64Array length in the 3D factory branch](https://github.com/w3c/csswg-drafts/commit/21b4e8ca22e482b6bacd4fe4297cac72138f018a) (2026-11-10)
- [Make the property-index table put the grammar on a line by itself so it's more readable.](https://github.com/w3c/csswg-drafts/commit/a956b808c2f5e5e854be97b2030cad583903b94f) (2026-11-20)
- [Update build-specs to split the build and deploy jobs, and update deps generally](https://github.com/w3c/csswg-drafts/commit/24fa5bcc69433a5c3466fa5c6806ac692ef1041f) (2026-11-20)
- [Remove historical scripts, create a README documenting the remaining scripts](https://github.com/w3c/csswg-drafts/commit/67af47a451d6445add72fc1a58406770039171df) (2026-11-20)
- [Add the all-css combiner script, integrated into the build-specs CI run.](https://github.com/w3c/csswg-drafts/commit/24152e8aafecc9ecefdf3da9eb1f91512873cc53) (2026-11-20)
- [set up the project](https://github.com/w3c/csswg-drafts/commit/4313f6432c55ec899e301f8a6348671af03ab06b) (2026-11-17)
- [[css-anchor-position-1][editorial] Fix position options list reference (#14811)](https://github.com/w3c/csswg-drafts/commit/64b2bf97b28d70d7780917940aef20ed5bd3356f) (2026-11-19)
- [[css-anchor-position-1] Link to the exported invisible box definition](https://github.com/w3c/csswg-drafts/commit/e173e92cbdc47851d8a03cd5eb0cc9f3a837aa59) (2026-11-14)
- [[css-anchor-position-1] Use @position-try in the !important rule](https://github.com/w3c/csswg-drafts/commit/592504e15a7e38b9597d511ab02df70639ee567f) (2026-11-14)
- [[css-forms-1] Fix the unchecked checkbox and radio selector list](https://github.com/w3c/csswg-drafts/commit/58da0aa7f9391092d1c2caf0082fa9e9c8cdafe7) (2026-11-14)
- [[css-color-4][editorial] WPT](https://github.com/w3c/csswg-drafts/commit/5e83e63e7561e02f24fdccf30b08ebd222eb794c) (2026-11-18)
- [[css-color-6][editorial] WPT](https://github.com/w3c/csswg-drafts/commit/b5f834a51005187ab8d92b7fdc76817e877b53dc) (2026-11-18)
- [[css-color-6] Link to issues regardig the blend colorspace, and describe the constraints (RGB space defined on 0 .. 1) #13254](https://github.com/w3c/csswg-drafts/commit/4a750c783cefebb96ef1f4112a73c04eea13861d) (2026-11-18)
- [[pointer-animations-1][editorial] Prepare for FPWD, #14654](https://github.com/w3c/csswg-drafts/commit/bdbebbb74d96a667ead3c7e429260706b01eb426) (2026-11-18)
- [[filter-effects-2][editorial] Prepare for FPWD #14654](https://github.com/w3c/csswg-drafts/commit/19a8f86f9ba8823af93cdda9562b0190b4ec60b4) (2026-11-18)

---

# Vigilancia semanal de CSS — 2026-11-30

## MDN Web Docs — cambios en la referencia de CSS
- [Fix typo and improve description of text-autospace-size (#46728)](https://github.com/mdn/content/commit/62d5bbb71d2ebf5522e48faf469b8fabfc1c1d0d) (2026-11-29)
- [New guide: CSS rule insets (#46516)](https://github.com/mdn/content/commit/19fbab455d3289be83e951798d5da060711a7291) (2026-11-27)
- [New data type: random-key (#46721)](https://github.com/mdn/content/commit/bbbce8b9761fb821c0688f0e40a4673b52bc3648) (2026-11-27)
- [color and hue interpolation methods (#46699)](https://github.com/mdn/content/commit/42994d9657fd9771d5c45579521d947ba5babc05) (2026-11-25)
- [Fix typos in four pages (#46712)](https://github.com/mdn/content/commit/8cabac65af6de8faa8ef7af3389d4b6b601a4cb4) (2026-11-25)
- [created the text-autospace-size property (#46671)](https://github.com/mdn/content/commit/a32e2ce750837a97815278ef91aa07d3d3f73719) (2026-11-25)
- [Add docs for `wrap-inside` CSS property (#46511)](https://github.com/mdn/content/commit/eeebbb874aeb67641b37122adf7aac42c5b8f45a) (2026-11-25)
- [Update <alpha-value> to meet template and include associated functions. (#46700)](https://github.com/mdn/content/commit/bb5ced11c285b1039e5ee64484ca5609e45a2e93) (2026-11-25)
- [Add associated properties section to CSS function page (#46689)](https://github.com/mdn/content/commit/8e660776b8b6557d4166f97bc1a8f26e056e7362) (2026-11-25)
- [Update CSS values and units guide function lists (#46564)](https://github.com/mdn/content/commit/f1e9b613e408f42cb24ceb4f7ef3fb561b8f427f) (2026-11-24)
- [Add docs for `hyphenate-limit-lines` CSS property (#46510)](https://github.com/mdn/content/commit/2f5d0e19eb706f36f837b84855f581f4bd087d15) (2026-11-24)
- [Fix formatting issues/grammar in CSS landing/index page documentation (#46667)](https://github.com/mdn/content/commit/f93014556381d466117cc25fb6b091b0f5011411) (2026-11-24)
- [Add associated properties for <absolute-size> data type (#46598)](https://github.com/mdn/content/commit/1c750f4aaa4462d570112a79df5e779d892e9a8d) (2026-11-24)
- [Update filter effects documentation with new entries (#46669)](https://github.com/mdn/content/commit/5a1da3161b739a7bc7f110fbd38721376c9bb27f) (2026-11-24)
- [Remove 's' from anchors- keywords of position-visibility (#46599)](https://github.com/mdn/content/commit/3858458a5c5bbaa528b76a09e35b7732b0a0ec0f) (2026-11-24)

## CSSWG Drafts — cambios en especificaciones
- [[css-spatial-1] Fix markup error](https://github.com/w3c/csswg-drafts/commit/5f4a01b6896384f755afa875018d7a9f0975d6c4) (2026-11-30)
- [[css-spatial-1] Allow arbitrary rotation in environment-map](https://github.com/w3c/csswg-drafts/commit/cbb6fd3ce62f1c6a8726fcafc29742efb963683c) (2026-11-30)
- [[css-spatial-1] Clarify prioritization of orbit axes](https://github.com/w3c/csswg-drafts/commit/9e39f5f7818d9b877fce829f2106dff34cb9065a) (2026-11-30)
- [[css-syntax-3][editorial] Removed redundant loop in railroad diagram for ws*](https://github.com/w3c/csswg-drafts/commit/58992e551e4a0fcd809b6aea3da11af7daff9c0c) (2026-11-29)
- [[css-spatial-1]: Demore erroneous whitespace](https://github.com/w3c/csswg-drafts/commit/7027ab6fdf3c98d9c44666820041cb075b0e28dd) (2026-11-27)
- [[cssom-1] Expose the CSS namespace beyond Window; pin existing partials #14229](https://github.com/w3c/csswg-drafts/commit/6f177f4c13fbc3153474b66e88c25cf58ce5cfdd) (2026-07-31)
- [[css-spatial-1] Make environment-map and the environment shorthand per-layer](https://github.com/w3c/csswg-drafts/commit/9c7ee53130057fa90efcc01c80e03478e87a9b9f) (2026-11-25)
- [[css-spatial-1] Fix swapped initial values of z-align-self/z-align-items](https://github.com/w3c/csswg-drafts/commit/043c6ab5a0984cd999abf5c8b8615d80ccb797f7) (2026-11-25)
- [[css-spatial-1] Declare place-self/place-items extensions as partial propdefs](https://github.com/w3c/csswg-drafts/commit/4bb74b139c04af350912b1b2fbc7474c4a236715) (2026-11-25)
- [[css-spatial-1][editorial] Fix dfn-for on environment-map and format values](https://github.com/w3c/csswg-drafts/commit/0dcf749a119dc5820e0aeb46993487c625243522) (2026-11-25)
- [[css-spatial-1][editorial] Use <<'property'>> for property grammar references](https://github.com/w3c/csswg-drafts/commit/5d23ee7e29c121d5236656feb7a5ef3725f002d6) (2026-11-25)
- [[css-masking-1][editorial] fix autolink](https://github.com/w3c/csswg-drafts/commit/98292d4403cbe9bda1fe9944f758f152e8a77274) (2026-11-24)
- [spelling](https://github.com/w3c/csswg-drafts/commit/e05d271a899c006195bf28795bfa812f24fe7071) (2026-11-23)
- [copy-pasta](https://github.com/w3c/csswg-drafts/commit/a99370db6236f6d58c6256493d65f73c01ac1441) (2026-11-23)
- [[css-masking-1] Reference CSS Color 4 for definitions of relative luminance and how to calculate it. #14852](https://github.com/w3c/csswg-drafts/commit/ccbd08ec339b79d54974a2bae44f812484c8ef6e) (2026-11-23)
- [[css-color-4][editorial] Update changes](https://github.com/w3c/csswg-drafts/commit/f4fb179bb30db6c152982587f3982e0486802859) (2026-11-23)
- [[css-color-4] Explain RGB to Luminance conversion in more detail, with notes on numerical precision, and pre-calculate conversion factors for all predefined RGB spaces #14852](https://github.com/w3c/csswg-drafts/commit/82c61c52ea140d227b91143e9fc0b3b67d1a1257) (2026-11-23)
- [[css-color-4] Define relative and absolute luminance](https://github.com/w3c/csswg-drafts/commit/11dda14e7d3338ab80f9df115e9816ba7a925eac) (2026-11-23)

---

# Vigilancia semanal de CSS — 2026-12-07

## MDN Web Docs — cambios en la referencia de CSS
- [delete background-repeat-x and background-repeat-y pages (#46907)](https://github.com/mdn/content/commit/c9bd79b922249ab12372c2aaba4effbe7caf12ad) (2026-12-07)
- [Spacing fix (#46842)](https://github.com/mdn/content/commit/aa92eb0b957d1e2a477faa21add93a5eb8c0ddc4) (2026-12-03)
- [Update <baseline-position> data type (#46817)](https://github.com/mdn/content/commit/85ed6d42ddf8619c8bca4b18483789e4102ca5bd) (2026-12-03)
- [<basic-shape> data type assocated properties and description (#46826)](https://github.com/mdn/content/commit/80519fd50bee50a8d043706712c0b124e951384a) (2026-12-03)
- [CSS <angle> data type  (#46827)](https://github.com/mdn/content/commit/dbcc29355d6ccaeeb387f70408ab77526a372877) (2026-12-03)
- [Update <axis> data type documentation (#46811)](https://github.com/mdn/content/commit/64a068c0ea4aa7ae56c85a213d59925c2142c178) (2026-12-03)
- [Update to CSS circle() function (#46824)](https://github.com/mdn/content/commit/fd1c7246843187a9f7c126991d18be6feb829267) (2026-12-03)
- [Add associated functions to <angle-percentage>  (#46828)](https://github.com/mdn/content/commit/7a7d0af85d7ae05b27fff6f5903dfae9fd0a1c51) (2026-12-03)
- [Close unclosed CSS rules in two examples (#46774)](https://github.com/mdn/content/commit/72aed6ccb177c3121f9895079173a7be7d8977f0) (2026-12-02)
- [Re-add white-space-trim to text guide (#46717)](https://github.com/mdn/content/commit/285647d260f10a9b5dc307fe97f93c9f9ae58eb6) (2026-12-01)
- [Add random-item() CSS function page (#46579)](https://github.com/mdn/content/commit/8ccbb2a6a7f6df549f6e594c420051b3caa145e9) (2026-11-30)
- [Fix typos and links (#46773)](https://github.com/mdn/content/commit/400b4d3d81d0ab35f3cc035234b754ead18faad9) (2026-11-30)

## CSSWG Drafts — cambios en especificaciones
- [[css-spatial-1] Mark open issue in draft. #14899](https://github.com/w3c/csswg-drafts/commit/7165e47d6189367340e6e33a6913826619994150) (2026-12-07)
- [[css-spatial-1][editorial] Fix bikeshed error](https://github.com/w3c/csswg-drafts/commit/5078bf9282a733e66f19f692ee7ff532f57c9842) (2026-12-07)
- [[css-spatial-1] Reminder that y-axis is down.](https://github.com/w3c/csswg-drafts/commit/6408c84a399d5e1cc3f54fc7116aadae0bc64231) (2026-12-07)
- [[css-color-4][explainer] Linkify](https://github.com/w3c/csswg-drafts/commit/9e5204fbd341d61a95988631cd968b576a8e8f9b) (2026-12-07)
- [[css-color-4][explainer] gamut mapping figure](https://github.com/w3c/csswg-drafts/commit/5b5ef76fd95260b72ed24d93cb83729b3b355475) (2026-12-07)
- [[css-color-4][explainer] pretty diagrams](https://github.com/w3c/csswg-drafts/commit/f7f499ba34f028c21923209c674823bbb4b7c585) (2026-12-06)
- [Fix typo](https://github.com/w3c/csswg-drafts/commit/e6045781852c9467ecc7c803a952edcdfa456c73) (2026-12-05)
- [[css-color-4][explainer] User needs](https://github.com/w3c/csswg-drafts/commit/b3d6062bd52e6785534e54105f05dcb22dcef65e) (2026-12-04)
- [[css-color-5][editorial] Link Issue 14487 in changes](https://github.com/w3c/csswg-drafts/commit/a3f5f4218d431d587bc550f83ab6e29f8af86cca) (2026-12-04)
- [[css-color-5][editorial] linkfix](https://github.com/w3c/csswg-drafts/commit/adf16463ff3ff0ed3687ce8b890cc0fbdd80db0c) (2026-12-04)
- [[css-color-5] Define serialization of light-dark() and other origin colors (#14115)](https://github.com/w3c/csswg-drafts/commit/602092c77c70f5f7c2316f68c0c65daf7519177b) (2026-12-04)
- [[css-color-4][editorial] List two color-mix tests as not relevant for this level](https://github.com/w3c/csswg-drafts/commit/18878f6c631bc58b8d358b9659da53120cf83b4a) (2026-12-04)
- [[css-color-4] Define which colors interpolate in sRGB by default #14714](https://github.com/w3c/csswg-drafts/commit/0808413d26663e20518b9dc0ad38e9d0ee55c59d) (2026-12-04)
- [[css-color-5] Keep explicit alpha when serializing relative colors](https://github.com/w3c/csswg-drafts/commit/a1755f055ff0c16562576cc221b39a6a63c07555) (2026-12-04)
- [[css-color-5] Use a tolerance when comparing color-mix() percentages with 100%/N (#13320)](https://github.com/w3c/csswg-drafts/commit/041a213e5203ce006eb116be44f74ad360d810d1) (2026-12-04)
- [[css-color-5][editorial] Correct two examples](https://github.com/w3c/csswg-drafts/commit/0fe833c71c78b70111d8c1c4fc74eb731455a719) (2026-12-04)
- [[css-color-5] Clarify color-mix() serialization edge cases (#10772)](https://github.com/w3c/csswg-drafts/commit/e59e4eece3909ca034015c20ba261e66926b41bc) (2026-12-04)
- [[css-fonts-4] Remove @historical-forms #13826](https://github.com/w3c/csswg-drafts/commit/b6ac2174a3fb9780aa1b1c10dff4dfd8f917534a) (2026-12-03)
- [[css-fonts-4] Add oblique-only to the font-synthesis shorthand #14887](https://github.com/w3c/csswg-drafts/commit/3ebc1b08341fe2844f8518a492c21d69d1007c67) (2026-12-03)
- [[css-fonts-4][editorial] Correct the feature tags in the @swash example](https://github.com/w3c/csswg-drafts/commit/1c6be961966baceadc98469582786e0fb0d09a57) (2026-12-03)
- [[css-fonts-4] Remove parse-time upper limits on @styleset and @character-variant indexes #14657](https://github.com/w3c/csswg-drafts/commit/2cae9fa41277e9554ed3da29b8dd3f35a837c5ba) (2026-12-03)
- [[css-color-5][editorial] Relative alpha is no longer at risk #13705](https://github.com/w3c/csswg-drafts/commit/01e8e9592c077c5ec25a4e0fa3c90b0b3be81cc1) (2026-12-03)
- [[css-color][editorial] Update changes, more wpt](https://github.com/w3c/csswg-drafts/commit/9b64398597933930fc620c4d81fb84249b6e7402) (2026-12-03)
- [[css-color] Move 7-color calibrated inks to CSS Color 6; CSS Color 5 is now restricted to CMYK. #13705](https://github.com/w3c/csswg-drafts/commit/83d94e179434c00a9e9457b44fb43efccb0bab97) (2026-12-03)
- [[css-fonts-4][editorial] Remove the dropped font-variant descriptor from two examples #2531](https://github.com/w3c/csswg-drafts/commit/4dcd79e979d92315b0442865f095c8254d003434) (2026-12-03)
