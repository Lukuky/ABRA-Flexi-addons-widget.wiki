[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/tasks](../wiki/addons-widget.tasks) / createTaskAddons

# Function: createTaskAddons()

> **createTaskAddons**(`component`): `Task`\<readonly \[`any`, `any`, `any`, `any`, `any`, `any`, `any`, `any`, `any`\], `void`\>

Defined in: [src/components/addons-widget/tasks.ts:41](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/aa234f38ce2b81fb90285d935178c81be440ebf8/src/components/addons-widget/tasks.ts#L41)

Creates a task to fetch addons.

This task fetches a paginated list of addons based on the provided filters (e.g., locale,
category, search phrase). It updates the `_currentAddons` and `_addonsTotalPages` states
of the provided component. The task runs automatically when the component is initialized.

## Parameters

### component

`any`

The component instance that uses this task.

## Returns

`Task`\<readonly \[`any`, `any`, `any`, `any`, `any`, `any`, `any`, `any`, `any`\], `void`\>

A Lit Task instance for fetching addons.
