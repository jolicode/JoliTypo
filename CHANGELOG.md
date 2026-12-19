CHANGELOG
=======

### 2.1.0 (2026-12-19) ###

* Add support for PHP 8.6
* Add `Emoji` fixer, which binds an emoji closing a sentence to the word before it (a non-breaking space, or a word joiner where there is no space) so that it never ends up alone at the beginning of a line; it is now a recommended rule of every locale, after `NoSpaceBeforeComma` (#151)
* `Unit` also adds a non-breaking space between a number and a symbol or an emoji (`3 🍕`) (#151)
* `SmartQuotes` closes quotations with `”` instead of `“` in Croatian, Hungarian, Polish, and Romanian: `„…”` (#160)
* `SmartQuotes` uses `»…«` for nested quotations in Hungarian and Polish (Polish used `«…»`), and `‘…’` in Croatian (#160)
* Refresh the demo website: add the `Emoji` fixer, run it on PHP 8.6 built with `lyrixx/php-wasm-builder`, and keep the line feeds of the result

### 2.0.0 (2026-09-24) ###

* BC Break: **Parse HTML with `\Dom\HTMLDocument`, the HTML5 parser shipped with PHP 8.4: a complete document is now fixed and returned with its doctype, `<html>`, `<head>` and `<body>` (#4)**
* Output change: **The fixed HTML is always UTF-8: non-ASCII characters are no longer replaced by HTML entities (`é` instead of `&eacute;`), and the output no longer depends on the libxml version**
* Require PHP 8.4 or higher
* Mark `Fixer::RECOMMENDED_RULES_BY_LOCALE` and the `Numeric` fixer with the `#[\Deprecated]` attribute of PHP 8.4, so that PHP itself reports their use
* `StateNode` (internal) exposes its node, parent and document as read-only properties instead of getters
* Run the test suite on PHPUnit 13 directly, `symfony/phpunit-bridge` is no longer used
* `Fixer::fix()` no longer throws `InvalidMarkupException`, the HTML5 parser accepts any markup
* Fix the PHAR: the library was missing from it (it was pulled in through a symlink, which the PHAR builder does not follow), so `--list-rules` and every fix failed with a class-not-found error

### 1.8.0 (2026-09-23) ###

* Require PHP 8.3, modernize the code base and fix the CI matrix
* Convert pairs of single quotes to nested quotation marks in SmartQuotes
* Add `UnicodeNormalization` fixer, which converts decomposed characters (`e` + combining acute accent) to their composed form (`é`, Unicode NFC); it is now the first recommended rule of every locale (#27)
* Require `symfony/polyfill-intl-normalizer`, so that `UnicodeNormalization` works without the `intl` extension
* Add the `UnicodeNormalization` fixer to the demo website, replace the deprecated `FrenchNoBreakSpace` by `SpaceBeforePunctuation` there, and run the current JoliTypo instead of a March 2024 snapshot (#143)
* Stop treating line breaks as spaces in `Fixer::ALL_SPACES`, so that `Unit`, `Dimension`, `Trademark`, `NoSpaceBeforeComma` and `SpaceBeforePunctuation` no longer join lines together (#88)
* Fix `SmartQuotes` mistaking inch and second marks (`5'6"`, `27"`) for closing quotes (#32)
* Expose `Hyphen` fixer options (`leftMin`, `rightMin`, `wordMin`)
* Bind the spaces around a dash in `Dash`: a no-break space towards the incise it opens or closes, and on both sides of a range (#122)
* Fix `Hyphen` fixer adding new soft hyphens every time already fixed content is fixed again: words already containing a soft hyphen are now left untouched (#57)
* Fix `Unit` fixer producing invalid UTF-8 when a no-break space is followed by a letter or a digit, which made the following fixers empty the text node (#57)
* Match the spaces of `SmartQuotes` with the `u` modifier, so that a quote preceded by a narrow no-break space is converted, and leave a content that is not valid UTF-8 untouched instead of returning null
* Require PHP 8.3 or higher in `composer.json` (announced in 1.6.0, but the constraint still allowed PHP 8.1 and 8.2)
* Require `org_heigl/hyphenator` ^3.2, the version whose dictionaries the test suite expects
* CI: run the push workflow on `main` and really install the lowest dependencies in the "prefer lowest" job
* Add native return types to `Fixer`, `StateBag` and the built-in fixers, and type the class constants
* Update French fixture for org_heigl/hyphenator 3.2.0
* Update GitHub Actions, harden security
* Update toolings, add php-cs-fixer and phpstan, run them in CI

### 1.7.0 (2026-03-30) ###

* Add `SpaceBeforePunctuation` fixer for locale-aware punctuation spacing
* Add `LocaleConfig` class for centralized locale configuration
* Extend `SmartQuotes` to support 45+ languages via `LocaleConfig`
* Deprecate `FrenchNoBreakSpace` fixer in favor of `SpaceBeforePunctuation`
* `SmartQuotes` now converts pairs of single quotes (`'quoted'`) to the nested quotation marks of the locale ('…', ‚…‘, "..."...), which can be customized with `setNestedOpening()` and `setNestedClosing()` (#69, #75)

### 1.6.0 (2025-12-15) ###

* Reduced the package size
* Improved documentation and demo
* Add support for PHP 8.5
* Drop support for PHP < 8.3
* Add support for Symfony 8
* Drop support for Symfony < 6.4

### 1.5.0 (2025-04-25) ###

* Add support for PHP 8.3, 8.4
* Add support for Symfony 7
* Drop support for PHP < 8.1
* Drop support for Symfony < 5.4 and 6.1, 6.2, and 6.3
* Drop support for Twig < 2

### 1.4.0 (2022-12-22) ###

* Drop support for Symfony < 4.4
* Add support for Symfony ^6.0
* Run tests on PHP 8.1
* Run tests on PHP 8.2

### 1.3.0 (2022-05-30) ###

* Add PHAR generation to use the library in CLI context
* Automatically generate a GitHub release when a new tag is pushed
* Automatically add PHAR to GitHub release
* Drop support for PHP < 7.4

### 1.2.0 (2021-08-30) ###

* Switch from Travis to GitHub Action
* Bump `org_heigl/hyphenator` to 2.6.1
* Drop support for PHP < 7.2

### 1.1.0 (2020-04-11) ###

* drop Symfony 2 support for the Bundle
* add Symfony 5 support for the Bundle
* better tests
* fix a full DOM dump error occurring on Ubuntu PHP 7.3

### 1.0.5 (2019-07-01) ###

* add an exception for "de-ch" SmartQuote style
* fix deprecation messages in Symfony

### 1.0.4 (2018-11-26) ###

* fix Bundle namespace
* PHP minimum required version is now 5.6

### 1.0.3 (2018-09-04) ###

* add built-in support for Symfony and Twig

### 1.0.2 (2017-03-31) ###

* fix PHP CS Fixer configuration and version
* fix #30 deprecate the PHP 7 reserved word Numeric class in favor of Unit

### 1.0.1 (2015-12-13) ###

* fix #28, NoSpaceBeforeComma should not change spaces inside digits

### 1.0 (2015-12-13) ###

* add Numeric fixer, adding NoBreakSpace between numeric and their units, fix #15
* PSR2 and Symfony coding standard applied everywhere
* add `fixString` method to bypass the DomDocument parsing and directly run the fixers on a string
* better handling of common spaces in texts to fix (do not use `\s` anymore)
* :warning: replace `EnglishQuotes`, `FrenchQuotes`, `GermanQuotes` by the new `SmartQuotes`! A BC layer is provided.

### 0.2.0 (2015-07-13) ###

* new NoSpaceBeforeComma fixer, cleaning badly placed spaces close to commas
* add NoBreakSpace inside french quotes automatically

### 0.1.4 (2014-06-17) ###

* add HHVM tests on travis
* add libxml to composer requirements
* set APC 3.1.11 as conflict (https://bugs.php.net/bug.php?id=62190)
* do not process empty contents
* apply `mb_convert_encoding($content, 'HTML-ENTITIES', $encoding)` on all contents to fix encoding
* workaround for old (2.6.32) libxml versions (#7)
* better Org_Heigl_Hyphenator version requirement

### 0.1.3 (2013-11-15) ###

* test on PHP 5.5 ok
* better error messages
* fix edge case when the opening quote in right after an `(`
* regexp was capturing UTF8 sequence, some octets were eaten in some cases. Added the "u" modifier to disable this feature from the preg_replace function

### 0.1.2 (2013-09-10) ###

* Fix Org_Heigl_Hyphenator version to >= v2.0.3 (issue with spaces in the previous ones)

### 0.1.1 (2013-09-06) ###

* Fix double quote mess on complex DOM, the sibling fixer was runned after the simple regexp,
so his own regexp were useless
* `fixViaState` only replace the first matching occurrence, fix issue on multi-lines DOMText
* Add GermanQuotes fixer

### 0.1 (2013-08-29) ###

* Initial release, ready for test and production
