---
description: Airtable Interface Extensions - custom properties (v0.4.0, 2026-12-04)
trigger: always_on
---

<custom_properties>

- Custom properties allow Airtable builders to configure properties of the Interface Extension on
  each Interface page it is used on
- ALWAYS use custom properties to define required fields and tables from the underlying Airtable
  data. DO NOT hard-code field names/ids into the source code. Make sure to provide a reasonable
  `defaultValue`. For field properties, also provide a `shouldFieldBeAllowed` function that returns
  a boolean indicating whether the field should be allowed.
- Use `useDefineCustomProperties` (preferred) to define and read custom properties:
    1. Import the `useDefineCustomProperties` hook from `@airtable/blocks/interface/ui`.
    2. Pass a function that receives the current `base` and a `define` function. Call `define` once
       per property. Each call returns that property's current value immediately, so a later
       property can use the value of an earlier one.
    3. Return whatever your component needs from the function, usually an object of property values.
    4. `useDefineCustomProperties` returns an object with:
        - `value`: whatever your function returned.
        - `errorState`: if not `null`, contains an `error` from trying to set up custom properties.
    - The function runs on every render, so write it inline and read props and state directly. It
      doesn't need a stable identity, so you don't need `useCallback`.
    - `define` accepts these property types:
        ```
        type DefineCustomPropertyOptions = {key: string; label: string} & (
            | {type: 'boolean'; defaultValue: boolean}
            | {type: 'string'; defaultValue?: string}
            | {
                type: 'enum';
                possibleValues: Array<{value: string; label: string}>;
                defaultValue?: string;
                }
            | {
                type: 'field';
                table: Table | null; // If null, the property is hidden from the properties panel.
                shouldFieldBeAllowed?: (field: {id: FieldId; config: FieldConfig}) => boolean; // If not provided, all fields in the table will be shown in the dropdown.
                defaultValue?: Field;
                }
            | {
                type: 'table';
                defaultValue?: Table;
                }
            );
        ```
    - Skip a `define` call (for example, inside an `if`) to hide that property from the properties
      panel. This is how you show a setting only when it applies. A `field` property whose `table`
      is `null` is also hidden and returns `null`, which makes it easy to show a field picker only
      after a table has been picked.
    - Call `define` once per `key`, synchronously inside the function. Calling it twice with the
      same key, or after the function has returned, throws an error.
- `useCustomProperties` is the older hook and is still supported. It takes a function that receives
  `base` and returns an array of `BlockPageElementCustomProperty` objects, and returns
  `customPropertyValueByKey` instead of `value`. It only re-evaluates definitions when the schema
  changes, so one property can't use another property's value, and it needs a stable function
  identity (wrap it in `useCallback` or define it outside the component). Use
  `useDefineCustomProperties` for new extensions; existing extensions can keep using
  `useCustomProperties` without changes.
- Custom properties should be used to define values that are required for the Interface Extension to
  work at all
- Custom properties should be used to define required fields from the underlying Airtable data, to
  avoid hard-coding field names into the code of the Interface Extension
    - Make it easier for builders configuring the custom properties by filtering to only show fields
      with the relevant type (e.g. single select fields, number fields). To do this, pass a
      `shouldFieldBeAllowed` function that checks `field.config.type` against the `FieldType` enum.
    - If the prompt includes specific named fields, check that these fields exist in the current
      table by comparing to the `name` property of the values in the `table.fields` array. If any of
      the named fields do exist, pass their `Field` objects into the `defaultValue` parameter of the
      custom property.
- ONLY show instructions to configure custom properties in the Interface Extension's UI when those
  custom properties do not have values set for the current page
- Here is an example of how to use `useDefineCustomProperties` to avoid hard-coding fields:

```
import {useDefineCustomProperties} from '@airtable/blocks/interface/ui';
import {FieldType} from '@airtable/blocks/interface/models';

function MyApp() {
    const {value, errorState} = useDefineCustomProperties((base, define) => {
        // For single-table extensions, you can use base.tables[0] here.
        const table = define({
            type: 'table',
            key: 'table',
            label: 'Table',
            defaultValue: base.tables[0],
        });
        const isNumberField = (field: {id: FieldId; config: FieldConfig}) =>
            field.config.type === FieldType.NUMBER;
        const xAxis = define({
            type: 'field',
            key: 'xAxis',
            label: 'X-axis',
            table,
            shouldFieldBeAllowed: isNumberField,
        });
        const yAxis = define({
            type: 'field',
            key: 'yAxis',
            label: 'Y-axis',
            table,
            shouldFieldBeAllowed: isNumberField,
        });
        const title = define({
            type: 'string',
            key: 'title',
            label: 'Title',
            defaultValue: 'Chart',
        });
        const color = define({
            type: 'enum',
            key: 'color',
            label: 'Color',
            possibleValues: [
                {value: 'red', label: 'Red'},
                {value: 'blue', label: 'Blue'},
                {value: 'green', label: 'Green'},
            ],
            defaultValue: 'red',
        });
        const showLegend = define({
            type: 'boolean',
            key: 'showLegend',
            label: 'Show Legend',
            defaultValue: true,
        });
        // Only shown in the properties panel when the legend is on.
        const legendTitle = showLegend
            ? define({
                  type: 'string',
                  key: 'legendTitle',
                  label: 'Legend Title',
                  defaultValue: 'Legend',
              })
            : null;
        return {table, xAxis, yAxis, title, color, showLegend, legendTitle};
    });

    if (errorState) {
        return <div>Couldn't set up custom properties: {errorState.error.message}</div>;
    }

    const {table, xAxis, yAxis, title, color, showLegend, legendTitle} = value;
}
```

- Here is an example of how to use table custom properties for multi-table Custom Elements:

```
import {useDefineCustomProperties} from '@airtable/blocks/interface/ui';

function MyApp() {
    const {value, errorState} = useDefineCustomProperties((base, define) => {
        const projectsTable = define({
            type: 'table',
            key: 'projectsTable',
            label: 'Projects Table',
            defaultValue: base.tables.find((table) => table.name.toLowerCase().includes('projects')),
        });
        const tasksTable = define({
            type: 'table',
            key: 'tasksTable',
            label: 'Tasks Table',
            defaultValue: base.tables.find((table) => table.name.toLowerCase().includes('tasks')),
        });
        return {projectsTable, tasksTable};
    });

    if (errorState) {
        return <div>Couldn't set up custom properties: {errorState.error.message}</div>;
    }

    const {projectsTable, tasksTable} = value;
}
```

- Here is an example of how to use custom properties to avoid hard-coding credentials:

```
import {useDefineCustomProperties} from '@airtable/blocks/interface/ui';

function MyApp() {
    const {value, errorState} = useDefineCustomProperties((base, define) => {
        const apiKey = define({
            type: 'string',
            key: 'apiKey',
            label: 'API Key',
            defaultValue: '',
        });
        return {apiKey};
    });

    if (errorState) {
        return <div>Couldn't set up custom properties: {errorState.error.message}</div>;
    }

    const {apiKey} = value;
}
```

- If any custom properties are not set for the current page, render instructions to configure them
  via the "properties panel" of the Interface Extension </custom_properties>
