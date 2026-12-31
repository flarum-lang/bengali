# Bengali language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/bengali?color=success&label=stable)](https://packagist.org/packages/flarum-lang/bengali)
[![License](https://img.shields.io/packagist/l/flarum-lang/bengali)](https://packagist.org/packages/flarum-lang/bengali)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/bengali)](https://packagist.org/packages/flarum-lang/bengali/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/bengali)](https://packagist.org/packages/flarum-lang/bengali/stats)

Bengali translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`1.5.0`<!-- flarum-version-stop --> or newer.

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 1.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 2.x? [Go to the language pack for Flarum 2.x](https://github.com/flarum-lang/bengali/tree/2.x).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Bengali on Weblate](https://weblate.rob006.net/languages/bn/flarum/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (`master` branch, `translations/bn/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

**This language pack has no maintainer.** Nobody reviews its translations, and new versions are published automatically after about a week.

If you speak this language and want to look after this language pack, write in [this discussion](https://discuss.flarum.org/d/27519-the-flarum-language-project).

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/bengali:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/bengali` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/bengali
php flarum cache:clear
```

After updating with Extension Manager, clear the cache in the admin panel: open the *Tools* menu on the dashboard and select *Clear Cache*.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/bengali:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/bengali/issues) or on the [forum](https://discuss.flarum.org/d/40174).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum/bn/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/bn/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum/bn/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/bn/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/bn/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/bn/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum/bn/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/bn/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Translation status](https://weblate.rob006.net/widgets/flarum/bn/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-lscache/bn/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Translation status](https://weblate.rob006.net/widgets/flarum/bn/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-mobile-tab/bn/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/bn/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-my-tags/bn/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/bn.js).
