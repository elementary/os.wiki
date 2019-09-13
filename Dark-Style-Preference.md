# FreeDesktop.org Dark Style Preference (Draft)

This is a proposal for inclusion at FreeDesktop.org. An implementation is currently in progress for [elementary OS](https://elementary.io) and the Pantheon desktop environment. This document describes a method for desktop environments and apps to set and read a user preference for a dark style.

Heavily inspired by [the draft CSS web specification](https://drafts.csswg.org/mediaqueries-5/#descdef-media-prefers-color-scheme).

## Authors

- Cassidy James Blaede <cassidy@elementary.io>

## Introduction

Users may prefer their desktop and apps to use a dark style where supported. Rather than force this on all apps at the toolkit level, desktops should note a user preference for dark styles, and apps should read this preference then choose how to adapt their UI in response.

## Version 1.1 (draft)

Sep 13, 2019

<!--
### Schema

The dark preference should be implemented as the following scheme in GSettings:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<schemalist>
  <enum id="color-schemes">
    <value nick="no-preference" value="0" />
    <value nick="dark" value="1" />
  </enum>
  <schema path="/org/freedesktop/" id="org.freedesktop">
    <key name="prefers-color-scheme" enum="color-schemes">
      <default>"no-preference"</default>
      <summary>Prefers color scheme</summary>
      <description>Preferred visual style for system components like the Panel indicators. Possible values are “no-preference” and “dark”.</description>
    </key>
  </schema>
</schemalist>
```

The key is intentionally an `enum` instead of boolean to allow for future expansion if desired.
-->

### Desktop Environment Behavior

Desktops may offer a preference for a dark style to users in their standard desktop settings/preferences UI. Note that it is **not** explicitly a choice between "light" or "dark", as media or content-centric apps may still render dark when a dark preference is not explicitly set.

Consequently, desktops should present this to users as a "Prefer dark style" toggle (or similar) with appropriate copy detailing what it might affect. 

### Toolkit Behavior

…

### App Behavior

Apps should bind to this preference, appropriately updating their styling in response to changes. If an app provides an in-app toggle that includes a dark style, the app should also provide a "follow system preference" setting that is enabled by default.

#### No dark preference

The user has not expressed a specific preference for UI styling. As such, the app should use its normal styling, whether that is light or dark. For example, document-centric apps should remain light, and media-centric apps should remain dark.

#### Dark preference

The user has explicitly expressed that they prefer dark styled user interfaces. Consequently, the app should render itself in a dark style. Care should be taken so that the app UI is still contrast-compliant, for example by using desaturated accent colors to increase contrast and legibility.

If the app is already dark or using otherwise custom styling where a dark style does not make sense, it can safely ignore this preference.

---

See also: [The Need for a FreeDesktop Dark Style Preference](https://medium.com/@cassidyjames/the-need-for-a-freedesktop-dark-style-preference-614f501ae4ca)