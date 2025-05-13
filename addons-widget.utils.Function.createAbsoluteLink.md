[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/utils](../wiki/addons-widget.utils) / createAbsoluteLink

# Function: createAbsoluteLink()

> **createAbsoluteLink**(`url`): `string`

Defined in: [src/components/addons-widget/utils.ts:73](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/1a23b7a4c9ad4d20d9f5a83c75a4a7bbbb2f2bd9/src/components/addons-widget/utils.ts#L73)

Converts a URL to an absolute link.

If the URL does not start with "http://" or "https://", this function prepends "https://"
to ensure the link is absolute.

## Parameters

### url

`string`

The URL to convert to an absolute link.

## Returns

`string`

The absolute link.
