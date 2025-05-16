[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/addons-widget](../wiki/addons-widget.addons-widget) / WidgetElement

# Class: WidgetElement

Defined in: [src/components/addons-widget/addons-widget.ts:31](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L31)

Main addons widget Lit web component.

This component provides a user interface for browsing, searching, and managing addons
for the ABRA Flexi system. It supports localization, pagination, and integration with
external APIs for fetching addon data.

## Example

```html
<addons-widget addons-per-page="12" locale-select partner-id="123"></addons-widget>
```

## Extends

- `LitElement`

## Constructors

### Constructor

> **new WidgetElement**(): `WidgetElement`

Defined in: node\_modules/@lit/reactive-element/development/reactive-element.d.ts:527

#### Returns

`WidgetElement`

#### Inherited from

`LitElement.constructor`

## Other

### addonsPerPage

> **addonsPerPage**: `number` = `12`

Defined in: [src/components/addons-widget/addons-widget.ts:37](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L37)

***

### installEndpoint?

> `optional` **installEndpoint**: `string`

Defined in: [src/components/addons-widget/addons-widget.ts:38](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L38)

***

### localeSelect

> **localeSelect**: `boolean` = `false`

Defined in: [src/components/addons-widget/addons-widget.ts:39](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L39)

***

### partnerId?

> `optional` **partnerId**: `number`

Defined in: [src/components/addons-widget/addons-widget.ts:40](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L40)

***

### \_goBack()

> **\_goBack**(): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:82](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L82)

Changes the widget state to 'overview'.
Resets installation and uninstallation cycles.

#### Returns

`void`

***

### \_goToDetail()

> **\_goToDetail**(`event`): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:92](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L92)

Changes the widget state to 'detail' and sets the selected addon.

#### Parameters

##### event

`Event`

Event triggered by clicking on an addon card.

#### Returns

`void`

***

### \_inProgress()

> **\_inProgress**(): `boolean`

Defined in: [src/components/addons-widget/addons-widget.ts:178](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L178)

Checks if an installation or uninstallation process is in progress.

#### Returns

`boolean`

True if a process is in progress, otherwise false.

***

### \_install()

> **\_install**(): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:163](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L163)

Starts the addon installation process.

#### Returns

`void`

***

### \_localeChanged()

> **\_localeChanged**(`event`): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:136](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L136)

Changes the locale based on the selected value.

#### Parameters

##### event

`Event`

Event triggered by changing the locale dropdown.

#### Returns

`void`

***

### \_onlyByPartnerChanged()

> **\_onlyByPartnerChanged**(`event`): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:145](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L145)

Changes onlyByPartner state according to checkbox value and reset page number.

#### Parameters

##### event

`Event`

Event triggered by changing by-partner checkbox.

#### Returns

`void`

***

### \_renderAddonTags()

> **\_renderAddonTags**(): `TemplateResult`\<`1`\>

Defined in: [src/components/addons-widget/addons-widget.ts:272](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L272)

Renders the tags for the selected addon.

This section displays metadata about the selected addon, such as its categories
and supported variants, in a tag-like format.

#### Returns

`TemplateResult`\<`1`\>

The addon tags template.

***

### \_renderDetail()

> **\_renderDetail**(): `TemplateResult`\<`1`\> \| `HTMLDivElement`

Defined in: [src/components/addons-widget/addons-widget.ts:365](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L365)

Renders the detail view of the selected addon.

This function displays detailed information about the selected addon, including
its description, installation/uninstallation status, and any associated actions.
It also handles loading and error states for installation/uninstallation tasks.

#### Returns

`TemplateResult`\<`1`\> \| `HTMLDivElement`

The detail view template.

***

### \_renderFooter()

> **\_renderFooter**(): `TemplateResult`\<`1`\>

Defined in: [src/components/addons-widget/addons-widget.ts:430](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L430)

Renders the footer of the widget.

The footer displays navigation controls for pagination in the overview state
or action buttons (e.g., install/uninstall) in the detail state. It also includes
partner information and links if available.

#### Returns

`TemplateResult`\<`1`\>

The footer template.

***

### \_renderHeader()

> **\_renderHeader**(): `TemplateResult`\<`1`\>

Defined in: [src/components/addons-widget/addons-widget.ts:192](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L192)

Renders the header of the widget.

The header displays the title of the widget or the name of the selected addon
in the detail view. It also includes a back button in the detail view and
an optional locale selection dropdown.

#### Returns

`TemplateResult`\<`1`\>

The header template.

***

### \_renderOverview()

> **\_renderOverview**(): `TemplateResult`\<`1`\>

Defined in: [src/components/addons-widget/addons-widget.ts:299](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L299)

Renders the overview of addons.

This function displays a grid of addon cards. Each card represents an addon
with its name, logo, and additional metadata. It also handles loading and error
states for fetching addons.

#### Returns

`TemplateResult`\<`1`\>

The overview template.

***

### \_renderSearchFilters()

> **\_renderSearchFilters**(): `TemplateResult`\<`1`\>

Defined in: [src/components/addons-widget/addons-widget.ts:228](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L228)

Renders the search filters section.

This section includes a category dropdown, a search input field, and an optional
checkbox for filtering addons by partner. It allows users to filter and search
for addons.

#### Returns

`TemplateResult`\<`1`\>

The search filters template.

***

### \_resetSearch()

> **\_resetSearch**(): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:113](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L113)

Resets the search phrase and selected category.

#### Returns

`void`

***

### \_search()

> **\_search**(): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:127](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L127)

Sets the search phrase from the input field and resets the page number.

#### Returns

`void`

***

### \_searchOnEnter()

> **\_searchOnEnter**(`e`): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:154](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L154)

Triggers a search when the Enter key is pressed in the search input.

#### Parameters

##### e

`Event`

Keyboard event.

#### Returns

`void`

***

### \_uninstall()

> **\_uninstall**(): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:170](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L170)

Starts the addon uninstallation process.

#### Returns

`void`

***

### \_updateCategory()

> **\_updateCategory**(`e`): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:105](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L105)

Updates the selected category and resets the page number.

#### Parameters

##### e

`Event`

Event triggered by changing the category dropdown.

#### Returns

`void`

***

### render()

> **render**(): `TemplateResult`\<`1`\>

Defined in: [src/components/addons-widget/addons-widget.ts:503](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L503)

Main render function composing all render functions.

This function combines the header, content, and footer sections to create the
complete widget layout. It dynamically switches between the overview and detail
views based on the current widget state.

#### Returns

`TemplateResult`\<`1`\>

The complete widget template.

#### Overrides

`LitElement.render`

***

### updated()

> **updated**(`changedProperties`): `void`

Defined in: [src/components/addons-widget/addons-widget.ts:69](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L69)

Called when the component is updated.
Scrolls the content area to the top after each update.

#### Parameters

##### changedProperties

`Map`\<`string` \| `number` \| `symbol`, `unknown`\>

Map of changed properties.

#### Returns

`void`

#### Overrides

`LitElement.updated`

## styles

### styles

> `static` **styles**: `CSSResult` = `widgetStyles`

Defined in: [src/components/addons-widget/addons-widget.ts:34](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/6f76c165c73fcdd6968bb8435be76595cbe3c2fc/src/components/addons-widget/addons-widget.ts#L34)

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
