[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/utils](../wiki/addons-widget.utils) / removeRedundantHTML

# Function: removeRedundantHTML()

> **removeRedundantHTML**(`element`): `void`

Defined in: [src/components/addons-widget/utils.ts:12](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/b8246152f5d0f20a967d234f269a31f9fc8f669b/src/components/addons-widget/utils.ts#L12)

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
