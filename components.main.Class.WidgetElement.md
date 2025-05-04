[TSDoc GitHub Wiki Example](../wiki/modules) / [components/main](../wiki/components.main) / WidgetElement

# Class: WidgetElement

Defined in: [src/components/main.ts:82](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L82)

Main addons widget Lit web component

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

## Properties

### \_TaskCategories

> **\_TaskCategories**: `Task`\<readonly \[\], [`Category`](../wiki/components.main.%3Cinternal%3E.Interface.Category)[]\>

Defined in: [src/components/main.ts:331](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L331)

Task fetching all addons categories from Flexibee API to component's state

***

### addonsPerPage

> **addonsPerPage**: `number` = `8`

Defined in: [src/components/main.ts:304](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L304)

Maximum amount of addons on one page of overview

***

### styles

> `static` **styles**: `CSSResult`

Defined in: [src/components/main.ts:89](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L89)

All styles applied to widget component
Changes only able with rewriting styles for addons-widget selector
or by specifying undefined CSS variables rewriting default values

#### Overrides

`LitElement.styles`

## Methods

### \_goBack()

> **\_goBack**(): `void`

Defined in: [src/components/main.ts:395](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L395)

Change state (from detail) to overview

#### Returns

`void`

***

### \_goToDetail()

> **\_goToDetail**(`addon`): `void`

Defined in: [src/components/main.ts:403](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L403)

Change state to detail and set addon to be shown

#### Parameters

##### addon

[`Addon`](../wiki/components.main.%3Cinternal%3E.Interface.Addon)

Addon to be shown in detail

#### Returns

`void`

***

### \_localeCategoryName()

> **\_localeCategoryName**(`category`): `string`

Defined in: [src/components/main.ts:471](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L471)

#### Parameters

##### category

[`Category`](../wiki/components.main.%3Cinternal%3E.Interface.Category)

#### Returns

`string`

***

### \_localeChanged()

> **\_localeChanged**(`event`): `void`

Defined in: [src/components/main.ts:466](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L466)

Changing locale according to window.location URL

#### Parameters

##### event

`Event`

Event to target select element with locale codes

#### Returns

`void`

***

### \_removeStyles()

> **\_removeStyles**(`element`): `void`

Defined in: [src/components/main.ts:442](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L442)

Remove all style elements and attributes from element subtree including color attribute
Used for unify descriptions and perexes from Flexibee API

#### Parameters

##### element

`HTMLElement`

root of DOM subtree to have removed styles

#### Returns

`void`

***

### \_renderDetail()

> **\_renderDetail**(): `HTMLDivElement`

Defined in: [src/components/main.ts:576](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L576)

Render detail of selected addon as a component content

#### Returns

`HTMLDivElement`

style unified description of addon

***

### \_renderFooter()

> **\_renderFooter**(): `TemplateResult`\<`1`\>

Defined in: [src/components/main.ts:589](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L589)

Render footer for both widget states

#### Returns

`TemplateResult`\<`1`\>

footer element centered with pager (overview) or install button (detail)

***

### \_renderHeader()

> **\_renderHeader**(): `TemplateResult`\<`1`\>

Defined in: [src/components/main.ts:491](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L491)

Compose header of the component for both widget states

#### Returns

`TemplateResult`\<`1`\>

HTML with component header

***

### \_renderOverview()

> **\_renderOverview**(): `TemplateResult`\<`1`\>

Defined in: [src/components/main.ts:557](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L557)

Render function for cards of widget in #content
tabindex has to be present in <a> element because it has no href

#### Returns

`TemplateResult`\<`1`\>

#content with addon cards

***

### \_renderPreview()

> **\_renderPreview**(): `TemplateResult`\<`1`\>

Defined in: [src/components/main.ts:539](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L539)

Render component content in pseudo-state of loading fetching addons
Composed to have layout style same as result

#### Returns

`TemplateResult`\<`1`\>

#content with addons "empty" cards

***

### \_resetSearch()

> **\_resetSearch**(): `void`

Defined in: [src/components/main.ts:421](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L421)

Reset page number to zero and setting search phrase to empty string

#### Returns

`void`

***

### \_retrievePerex()

> **\_retrievePerex**(`addon`): `HTMLParagraphElement`

Defined in: [src/components/main.ts:455](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L455)

Getting perex out of addon fetched from Flexibee API

#### Parameters

##### addon

[`Addon`](../wiki/components.main.%3Cinternal%3E.Interface.Addon)

Addon to retrieve perex from

#### Returns

`HTMLParagraphElement`

addon perex in HTML

***

### \_search()

> **\_search**(): `void`

Defined in: [src/components/main.ts:431](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L431)

Set searchPhrase from text input (and cause fetching new addons)
Nulling the page number

#### Returns

`void`

***

### \_searchOnEnter()

> **\_searchOnEnter**(`e`): `void`

Defined in: [src/components/main.ts:480](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L480)

#### Parameters

##### e

`Event`

#### Returns

`void`

***

### \_updateCategory()

> **\_updateCategory**(`e`): `void`

Defined in: [src/components/main.ts:413](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L413)

Update category on categories select element change
Nulling the page number

#### Parameters

##### e

`Event`

Event for targeting select for the value

#### Returns

`void`

***

### connectedCallback()

> **connectedCallback**(): `void`

Defined in: [src/components/main.ts:381](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L381)

Fetch categories after connecting to DOM

#### Returns

`void`

#### Overrides

`LitElement.connectedCallback`

***

### render()

> **render**(): `TemplateResult`\<`1`\>

Defined in: [src/components/main.ts:616](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/e1c65f43be5f677e0033dc2b489efd9af822d816/src/components/main.ts#L616)

Main render function composing all render functions
Lit library use this function as component content default
component styles are applied on this DOM level

#### Returns

`TemplateResult`\<`1`\>

component template inner HTML

#### Overrides

`LitElement.render`
