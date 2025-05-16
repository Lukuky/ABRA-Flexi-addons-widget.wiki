[TSDoc GitHub Wiki](../wiki/modules) / [addons-loader/addons-loader](../wiki/addons-loader.addons-loader) / LoaderElement

# Class: LoaderElement

Defined in: [src/components/addons-loader/addons-loader.ts:19](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-loader/addons-loader.ts#L19)

A reusable loader component for displaying a spinning animation.

This component is designed to indicate loading states in the UI. It uses customizable
CSS variables for styling, allowing developers to adjust its size, colors, and animation
behavior. The loader is implemented as a circular spinner.

### Example Usage:
```html
<addons-loader style="--size: 3em; --main-color: #3498db;"></addons-loader>
```

## Extends

- `LitElement`

## Constructors

### Constructor

> **new LoaderElement**(): `LoaderElement`

Defined in: node\_modules/@lit/reactive-element/development/reactive-element.d.ts:527

#### Returns

`LoaderElement`

#### Inherited from

`LitElement.constructor`

## Other

### size

> **size**: `number` = `6`

Defined in: [src/components/addons-loader/addons-loader.ts:44](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-loader/addons-loader.ts#L44)

## rendering

### render()

> **render**(): `TemplateResult`\<`1`\>

Defined in: [src/components/addons-loader/addons-loader.ts:46](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-loader/addons-loader.ts#L46)

Invoked on each update to perform rendering tasks. This method may return
any value renderable by lit-html's `ChildPart` - typically a
`TemplateResult`. Setting properties inside this method will *not* trigger
the element to update.

#### Returns

`TemplateResult`\<`1`\>

#### Overrides

`LitElement.render`

## styles

### styles

> `static` **styles**: `CSSResult`

Defined in: [src/components/addons-loader/addons-loader.ts:20](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-loader/addons-loader.ts#L20)

Array of styles to apply to the element. The styles should be defined
using the css tag function, via constructible stylesheets, or
imported from native CSS module scripts.

Note on Content Security Policy:

Element styles are implemented with `<style>` tags when the browser doesn't
support adopted StyleSheets. To use such `<style>` tags with the style-src
CSP directive, the style-src value must either include 'unsafe-inline' or
`nonce-<base64-value>` with `<base64-value>` replaced be a server-generated
nonce.

To provide a nonce to use on generated `<style>` elements, set
`window.litNonce` to a server-generated nonce in your page's HTML, before
loading application code:

```html
<script>
  // Generated and unique per request:
  window.litNonce = 'a1b2c3d4';
</script>
```

#### Nocollapse

#### Overrides

`LitElement.styles`
