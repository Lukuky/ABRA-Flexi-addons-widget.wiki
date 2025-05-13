[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/utils](../wiki/addons-widget.utils) / retrievePerex

# Function: retrievePerex()

> **retrievePerex**(`addon`): `HTMLElement`

Defined in: [src/components/addons-widget/utils.ts:36](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/1a23b7a4c9ad4d20d9f5a83c75a4a7bbbb2f2bd9/src/components/addons-widget/utils.ts#L36)

Retrieves the perex (short description) from an addon and returns it as an HTML element.

The perex is cleaned using the `removeRedundantHTML` function to ensure it is free of unnecessary
styles and elements.

## Parameters

### addon

The addon object containing the perex as a string.

#### perex

`string`

## Returns

`HTMLElement`

The cleaned perex wrapped in a `<p>` element.
