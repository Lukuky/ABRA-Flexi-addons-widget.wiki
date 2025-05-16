[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/utils](../wiki/addons-widget.utils) / localeCategoryName

# Function: localeCategoryName()

> **localeCategoryName**(`category`, `locale`): `string`

Defined in: [src/components/addons-widget/utils.ts:54](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/21a64dcde83e7a44c0ddb4d3ca085d8dfae09516/src/components/addons-widget/utils.ts#L54)

Retrieves the localized name of a category based on the selected locale.

This function supports multiple locales (e.g., 'cs', 'sk', 'en', 'de') and falls back to the Czech
name (`nameCs`) if the locale is not recognized.

## Parameters

### category

[`Category`](../wiki/addons-widget.types.Interface.Category)

The category object containing localized names.

### locale

`string`

The selected locale (e.g., 'cs', 'sk', 'en', 'de').

## Returns

`string`

The localized category name.
