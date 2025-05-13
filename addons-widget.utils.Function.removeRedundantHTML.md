[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/utils](../wiki/addons-widget.utils) / removeRedundantHTML

# Function: removeRedundantHTML()

> **removeRedundantHTML**(`element`): `void`

Defined in: [src/components/addons-widget/utils.ts:12](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/1a23b7a4c9ad4d20d9f5a83c75a4a7bbbb2f2bd9/src/components/addons-widget/utils.ts#L12)

Removes all style elements and attributes from an element's subtree, including the `color` attribute.

This function is used to clean up and unify descriptions and perexes retrieved from the Flexibee API.
It removes unnecessary elements like `<style>`, `<br>`, and elements with the `icon` class, as well as
inline styles and empty `<p>` tags.

## Parameters

### element

`HTMLElement`

The root of the DOM subtree to clean.

## Returns

`void`
