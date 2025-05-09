[TSDoc GitHub Wiki](../wiki/modules) / [main](../wiki/main) / WidgetElement

# Class: WidgetElement

Defined in: [src/main.ts:104](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L104)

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

> **\_TaskCategories**: `Task`\<readonly \[\], [`Category`](../wiki/main.%3Cinternal%3E.Interface.Category)[]\>

Defined in: [src/main.ts:567](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L567)

Task fetching all addons categories from Flexibee API to component's state

***

### addonsPerPage

> **addonsPerPage**: `number` = `8`

Defined in: [src/main.ts:540](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L540)

Maximum amount of addons on one page of overview

***

### styles

> `static` **styles**: `CSSResult`

Defined in: [src/main.ts:111](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L111)

All styles applied to widget component
Changes only able with rewriting styles for addons-widget selector
or by specifying undefined CSS variables rewriting default values

#### Overrides

`LitElement.styles`

## Methods

### \_createAbsoluteLink()

> **\_createAbsoluteLink**(`url`): `string`

Defined in: [src/main.ts:731](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L731)

#### Parameters

##### url

`string`

#### Returns

`string`

***

### \_goBack()

> **\_goBack**(): `void`

Defined in: [src/main.ts:632](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L632)

Change state (from detail) to overview

#### Returns

`void`

***

### \_goToDetail()

> **\_goToDetail**(`addon`): `void`

Defined in: [src/main.ts:640](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L640)

Change state to detail and set addon to be shown

#### Parameters

##### addon

[`Addon`](../wiki/main.%3Cinternal%3E.Interface.Addon)

Addon to be shown in detail

#### Returns

`void`

***

### \_localeCategoryName()

> **\_localeCategoryName**(`category`): `string`

Defined in: [src/main.ts:716](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L716)

#### Parameters

##### category

[`Category`](../wiki/main.%3Cinternal%3E.Interface.Category)

#### Returns

`string`

***

### \_localeChanged()

> **\_localeChanged**(`event`): `void`

Defined in: [src/main.ts:711](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L711)

Changing locale according to window.location URL

#### Parameters

##### event

`Event`

Event to target select element with locale codes

#### Returns

`void`

***

### \_removeRedundantHTML()

> **\_removeRedundantHTML**(`element`): `void`

Defined in: [src/main.ts:679](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L679)

Remove all style elements and attributes from element subtree including color attribute
Used for unify descriptions and perexes from Flexibee API

#### Parameters

##### element

`HTMLElement`

root of DOM subtree to have removed styles

#### Returns

`void`

***

### \_renderAddonTags()

> **\_renderAddonTags**(): `TemplateResult`\<`1`\>

Defined in: [src/main.ts:797](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L797)

#### Returns

`TemplateResult`\<`1`\>

***

### \_renderDetail()

> **\_renderDetail**(): `HTMLDivElement`

Defined in: [src/main.ts:875](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L875)

Render detail of selected addon as a component content

#### Returns

`HTMLDivElement`

style unified description of addon

***

### \_renderFooter()

> **\_renderFooter**(): `TemplateResult`\<`1`\>

Defined in: [src/main.ts:887](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L887)

Render footer for both widget states

#### Returns

`TemplateResult`\<`1`\>

footer element centered with pager (overview) or install button (detail)

***

### \_renderHeader()

> **\_renderHeader**(): `TemplateResult`\<`1`\>

Defined in: [src/main.ts:743](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L743)

Compose header of the component for both widget states

#### Returns

`TemplateResult`\<`1`\>

HTML with component header

***

### \_renderOverview()

> **\_renderOverview**(): `TemplateResult`\<`1`\>

Defined in: [src/main.ts:818](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L818)

Render function for cards of widget in #content
tabindex has to be present in <a> element because it has no href

#### Returns

`TemplateResult`\<`1`\>

#content with addon cards

***

### \_renderSearchFilters()

> **\_renderSearchFilters**(): `TemplateResult`\<`1`\>

Defined in: [src/main.ts:768](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L768)

#### Returns

`TemplateResult`\<`1`\>

***

### \_resetSearch()

> **\_resetSearch**(): `void`

Defined in: [src/main.ts:658](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L658)

Reset page number to zero and setting search phrase to empty string

#### Returns

`void`

***

### \_retrievePerex()

> **\_retrievePerex**(`addon`): `HTMLParagraphElement`

Defined in: [src/main.ts:699](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L699)

Getting perex out of addon fetched from Flexibee API

#### Parameters

##### addon

[`Addon`](../wiki/main.%3Cinternal%3E.Interface.Addon)

Addon to retrieve perex from

#### Returns

`HTMLParagraphElement`

addon perex in HTML

***

### \_search()

> **\_search**(): `void`

Defined in: [src/main.ts:668](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L668)

Set searchPhrase from text input (and cause fetching new addons)
Nulling the page number

#### Returns

`void`

***

### \_searchOnEnter()

> **\_searchOnEnter**(`e`): `void`

Defined in: [src/main.ts:725](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L725)

#### Parameters

##### e

`Event`

#### Returns

`void`

***

### \_updateCategory()

> **\_updateCategory**(`e`): `void`

Defined in: [src/main.ts:650](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L650)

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

Defined in: [src/main.ts:617](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L617)

Fetch categories after connecting to DOM

#### Returns

`void`

#### Overrides

`LitElement.connectedCallback`

***

### render()

> **render**(): `TemplateResult`\<`1`\>

Defined in: [src/main.ts:947](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/71175984936e0a246fc46159c7967d97df59d74b/src/main.ts#L947)

Main render function composing all render functions
Lit library use this function as component content default
component styles are applied on this DOM level

#### Returns

`TemplateResult`\<`1`\>

component template inner HTML

#### Overrides

`LitElement.render`
