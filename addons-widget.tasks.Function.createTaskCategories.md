[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/tasks](../wiki/addons-widget.tasks) / createTaskCategories

# Function: createTaskCategories()

> **createTaskCategories**(`component`): `Task`\<readonly \[\], `void`\>

Defined in: [src/components/addons-widget/tasks.ts:14](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/1a23b7a4c9ad4d20d9f5a83c75a4a7bbbb2f2bd9/src/components/addons-widget/tasks.ts#L14)

Creates a task to fetch addon categories.

This task fetches a list of addon categories from the Flexibee API and updates
the `_categories` state of the provided component. The task runs automatically
when the component is initialized.

## Parameters

### component

`any`

The component instance that uses this task.

## Returns

`Task`\<readonly \[\], `void`\>

A Lit Task instance for fetching categories.
