[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/tasks](../wiki/addons-widget.tasks) / createTaskInstall

# Function: createTaskInstall()

> **createTaskInstall**(`component`): `Task`\<readonly \[\], `void`\>

Defined in: [src/components/addons-widget/tasks.ts:90](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/07185c54570ef20bc11efb05122c08e8c99cceae/src/components/addons-widget/tasks.ts#L90)

Creates a task to simulate the installation of an addon.

This task simulates the installation process of an addon. It updates the `_cycleInstall`
state to indicate that the installation is in progress. The actual installation logic
is not implemented yet and is currently mocked with a delay.

## Parameters

### component

`any`

The component instance that uses this task.

## Returns

`Task`\<readonly \[\], `void`\>

A Lit Task instance for simulating addon installation.
