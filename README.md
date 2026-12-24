# WCAG Scanner — архітектурні before/after fixtures

Власний, стабільний корпус before/after сторінок для регресійного
тестування [wcag-сканера](../..) — на відміну від сторонніх дзеркал
(напр. `legionerscu.github.io/bad-demo-mirror`), контент тут повністю
під нашим контролем і не може розійтися з очікуваним станом.

Кожна пара `<architecture>/{before,after}/index.html` містить кілька
навмисних, задокументованих дефектів під конкретні `ruleId` власних
Stage 3-модулів сканера. `manifest.json` — ground truth (хто писав
дефекти, той і знає точно, що має спрацювати, а що ні).

Корпус покриває **всі 31 власних `ruleId`** 9 Stage 3-модулів (2026-12-22,
`rule-coverage`/`cookie-consent-banner`/`ecommerce-dashboard` додано для
повного rule-level покриття — попередні 5 сторінок покривали ~13 з 31).

## Структура

| Папка | Архітектура | Дефекти |
|---|---|---|
| `static-html/` | Семантичний server-rendered HTML (gov/CMS) | heading-h1-missing, contrast-insufficient, image-alt-generic-or-filename, keyboard-positive-tabindex |
| `spa-hydration/` | Клієнтський SPA-віджет (модалка, fixed-хедер) | keyboard-trap, focus-obscured-minimum, keyboard-no-focus-indicator |
| `shadow-dom/` | Custom element з відкритим shadow root | contrast-insufficient, motion-autoplay-no-control (навмисно лише ці два — документована межа scope для інших модулів) |
| `div-soup-layout/` | Div-only верстка без landmark-тегів | heading-h1-missing + задокументований reading_level-пробіл (FN сьогодні, не регресія) |
| `narrow-viewport-reflow/` | Фіксована ширина / вузький viewport | reflow-horizontal-scroll-320, target-size-too-small |
| `rule-coverage/` | Звичайна контентна сторінка (довідковий портал) | bypass-blocks-missing, heading-h1-multiple, heading-level-skip, heading-empty-text, heading-like-text-not-marked-up, contrast-non-text-insufficient, resize-text-viewport-unit, auth-paste-blocked-enhanced, auth-paste-blocked-minimum, motion-no-reduced-motion-support |
| `cookie-consent-banner/` | Fixed-оверлей банер згоди на cookies (OneTrust/Cookiebot-подібний патерн) | keyboard-self-blur-on-focus, select-change-without-warning, focus-appearance-too-thin, keyboard-mouse-only-interactive, focus-obscured-enhanced, keyboard-trap, radio-group-not-labelled, link-text-not-descriptive, link-text-ambiguous-multiple-targets, label-not-in-name |
| `ecommerce-dashboard/` | Композитна сторінка крамниці (sticky-хедер, карусель, фільтри, картки) | heading-h1-missing, heading-level-skip, contrast-insufficient, contrast-non-text-insufficient, focus-obscured-minimum, focus-obscured-enhanced, keyboard-positive-tabindex, target-size-too-small, image-alt-generic-or-filename, form-field-placeholder-only-label, link-text-not-descriptive, radio-group-not-labelled, motion-autoplay-no-control (навмисний повтор 12 правил у ГЕНУЇННО іншому DOM-патерні — регресійна цінність, не падінг) |
| `mobile-only-nav/` | Бургер-меню + mobile-only CTA/іконки, приховані на десктопній ширині через CSS media-query (2026-12-23, та сама Webflow w-hide--lg/xl модель, що й живий кейс pomplya.com) | keyboard-no-focus-indicator, contrast-non-text-insufficient, target-size-too-small — усі 3 ПОВНІСТЮ недосяжні без MOBILE_VIEWPORT_PASS (фіксований 1280×720 viewport їх не бачить) — регресійний запобіжник саме на цей крок пайплайну, не на самі правила |

## Використання

Хоститься як GitHub Pages — кожна сторінка повинна бути доступна за
стабільним URL (`https://<user>.github.io/wcag-scanner-fixtures/<page>/before/`
і `.../after/`). Після публікації ці URL підставляються як новий
corpus-файл у `scripts/validation/corpora/` продуктового репозиторію —
той самий `run-*`/`classify`/`diff-baseline` інструмент, що й для ACT
Rules/GDS корпусів.
