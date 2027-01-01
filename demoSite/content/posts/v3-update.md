+++
title = "re-Terminal v3 update"
date = "2027-01-01"
author = "Mirus"
cover = "img/v3-update.png"
description = "re-Terminal works with the latest Hugo again. Here is what changed in v3 and how to upgrade your site"
tags = ["theme", "hugo"]
+++

## What is going on?

Hello. Hugo v0.170.0 removed LibSass, so re-Terminal v2 doesn't build on that version or anything newer. v3 fixes this: styles are compiled with Dart Sass now, and everything else that Hugo has deprecated is replaced too.

The design is the same, but you need to change a few things in your site.

## How to upgrade

1. Update Hugo to v0.174.0 or newer. The standard edition is enough
2. Install [Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass)
3. Update the theme. If you use it as a Hugo Module, change the path to `github.com/mirus-ua/hugo-theme-re-terminal/v3`
4. Update your config file:

```diff
-languageCode = "en-us"
+locale = "en-US"

+[languages.en]
+  label = "English"
+  title = "My site"
+
 [languages.en.params]
-  languageName = "English"
-  title = "My site"
```

Your hosting needs the new Hugo and Dart Sass too.

If your site has its own copies of theme files, you have to replace some of them. You can find the full list in [the upgrade guide](https://github.com/mirus-ua/hugo-theme-re-terminal#upgrading-from-v2-to-v3).

## What else is new?

- a page with its own `color` gets the matching light or dark background. Before, `color = "paper"` on a dark site gave dark text on a dark background
- `<html lang>` and `og:locale` use your full locale, for example `en-US` instead of `en`
- `hugo new` names a page bundle after its folder instead of "Index"

## Can't update Hugo yet?

No problem, stay on v2.4.4. It works with Hugo Extended from v0.128.0 to v0.169.0.

## Outro

Thanks to [tomwarner13](https://github.com/tomwarner13) for [reporting the problem](https://github.com/mirus-ua/hugo-theme-re-terminal/issues/58). If something breaks after the upgrade, please [open an issue](https://github.com/mirus-ua/hugo-theme-re-terminal/issues).
