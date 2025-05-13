[TSDoc GitHub Wiki](../wiki/modules) / [addons-widget/tasks](../wiki/addons-widget.tasks) / createTaskInstall

# Function: createTaskInstall()

> **createTaskInstall**(`component`): `Task`\<readonly \[\], `void`\>

Defined in: [src/components/addons-widget/tasks.ts:90](https://github.com/Lukuky/ABRA-Flexi-addons-widget/blob/f4109c559c00d0e286f6d851a4622758ac88de56/src/components/addons-widget/tasks.ts#L90)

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
