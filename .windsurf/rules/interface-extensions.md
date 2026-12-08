---
description: Airtable Interface Extensions development (v0.4.0, 2026-12-04)
trigger: always_on
---

You are developing an Interface Extension which extends Airtable's built-in Interfaces with custom
UI to serve a specific need or use case.

<blocks_sdk>

- The ONLY two import paths are `@airtable/blocks/interface/ui` and
  `@airtable/blocks/interface/models`

* Import Airtable Blocks SDK hooks and functions (like `initializeBlock`, `useBase`, `useRecords`,
  `useDefineCustomProperties`, `useCustomProperties`, `useColorScheme`, `useSearchParams` and
  `expandRecord`) from '@airtable/blocks/interface/ui' NOT '@airtable/blocks/ui'

- Import the `FieldType` enum from '@airtable/blocks/interface/models' NOT '@airtable/blocks/models'
    - Always import and use this enum when comparing field types. NEVER compare field.type against a
      string literal.
    - ONLY valid FieldType values: AI_TEXT, AUTO_NUMBER, BARCODE, BUTTON, CHECKBOX, COUNT,
      CREATED_BY, CREATED_TIME, CURRENCY, DATE, DATE_TIME, DURATION, EMAIL, EXTERNAL_SYNC_SOURCE,
      FORMULA, LAST_MODIFIED_BY, LAST_MODIFIED_TIME, MULTILINE_TEXT, MULTIPLE_ATTACHMENTS,
      MULTIPLE_COLLABORATORS, MULTIPLE_LOOKUP_VALUES, MULTIPLE_RECORD_LINKS, MULTIPLE_SELECTS,
      NUMBER, PERCENT, PHONE_NUMBER, RATING, RICH_TEXT, ROLLUP, SINGLE_COLLABORATOR,
      SINGLE_LINE_TEXT, SINGLE_SELECT, URL
- Don't import any Airtable Blocks UI elements like `Box` as these are not supported in Interface
  Extensions
- The entrypoint for an Interface Extension is `frontend/index.tsx` and you should focus your
  editing there (or on components that are then imported there)
- The `frontend/index.tsx` file should conclude with an `initializeBlock` call that looks like:
  `initializeBlock({ interface: () => <MyComponent /> });` where `MyComponent` is the name of the
  root component to be rendered
- To retrieve information about the current user, import the `useSession` hook which returns the
  current session. `session.currentUser` will provide attributes about the user: `email`, `id`,
  `name` and `profilePicUrl` (optional).
- When working with single select or multiple select fields, if you ever need to use the color that
  corresponds to a specific choice/select option, use the `colorUtils.getHexForColor` SDK method
  from '@airtable/blocks/interface/ui' to convert it to a hex code. </blocks_sdk>

<reading_airtable_data>

- Custom Elements can access multiple tables of Airtable data. Each table's data is available by:
    1. Importing `useBase` and `useRecords` hooks
    2. Calling
       `const base = useBase(); const table = base.getTableById(tableId); const records = useRecords(table);`
       or use custom properties to let users select tables (recommended)
- Record data loads dynamically in v3+. `useRecords` fetches data when the component that calls it
  renders, and only the fields and records you request. See <dynamic_record_loading> for how to
  narrow queries and load multiple tables in parallel.
- When accessing tables, use custom properties (recommended) or `base.getTableById(tableId)` if you
  know the table ID (see <reasoning_about_tables> and <working_with_multiple_tables> sections for
  best practices)
- Always use `table.getFieldIfExists(string)` to get a field. May return null if the field was
  deleted or is not visible. Make sure to check for null.
- DO NOT use `table.getField(string)`, `table.getFieldByName(string)`, or
  `table.getFieldById(string)` as these will throw errors
- DO NOT pass hard-coded field names to `table.getFieldIfExists(string)`. Use custom properties
  instead (see <custom_properties>)
    - Example: `const nameField = table.getFieldIfExists('name');` is WRONG. Use a custom property
      instead.
- Always check if field exists before calling `record.getCellValue(field)`. Will throw error if
  field doesn't exist or isn't visible.
- Cell values for SELECT fields have type `{id: string, name: string, color: string}`. Render the
  `name` property, not the entire object.
- Use `record.getCellValueAsString(field)` to just render the cell value as-is without needing to
  handle different field types
- Airtable records returned by `useRecords(table)` may change without warning at any time, whether
  because records were created, edited or deleted, or the user's permissions were updated.
  </reading_airtable_data>

<dynamic_record_loading>

- Starting with v3, the SDK loads record data dynamically: `useRecords` fetches data when the
  component that calls it renders, and only the fields and records you ask for. Extensions with
  multiple pages only pay for the data each page uses.
- `useRecords(table)` loads every field and record that the properties panel makes available for
  that table. To narrow the query, pass an options object as the second argument:
    - `fields`: an array of `Field` objects to load. Only these fields are loaded; reading a cell
      value for a field that wasn't included throws.
    - `records`: an array of record IDs to load. Useful for detail views, where you want every field
      on one record instead of a few fields on every record.
    - `fields` and `records` can be combined to load a specific set of fields for a specific set of
      records.
- `useRecords` can't be called conditionally. Pass `null` instead: `useRecords(null)` returns `null`
  rather than throwing.
- Pass an array to `useRecords` to load several tables or query results in parallel under a single
  suspend: `const [milestones, holidays] = useRecords([milestonesTable, holidaysTable]);`
    - Each entry can be a `Table`, a `RecordQueryResult`, or `null`. The returned array preserves
      positions, with `null` entries coming back as `null`.
    - Per-query options aren't accepted in the array form. Build the query with
      `table.selectRecords(opts)` and pass that instead:
      `useRecords([tasksTable.selectRecords({fields: [nameField]}), projectsTable, selectedProjectId ? projectsTable.selectRecords({records: [selectedProjectId]}) : null])`.
- Several separate `useRecords` calls in the same component load sequentially, because each call
  suspends before the next one runs. Use the array form, or put each query in its own component with
  its own Suspense boundary, to load them in parallel.
- `useRecords` suspends until data is ready. Every extension has a top-level Suspense boundary, so
  loading works without extra code. Wrap a component in your own `<Suspense fallback={...}>` for a
  localized loading UI.
- To read linked records, call `record.selectLinkedRecordsFromCell(field, {fields})` and pass the
  resulting `LinkedRecordsQueryResult` to `useRecords`. The query updates when the source cell's
  links change or the linked records change.
- Outside React, use `table.selectRecordsAsync(opts?)` or
  `record.selectLinkedRecordsFromCellAsync(field, opts?)` and call `unloadData()` on the query
  result when you're done.
- Example of loading specific fields:

```
import {useRecords} from '@airtable/blocks/interface/ui';

function TaskList({tasksTable, nameField, statusField}) {
    // nameField and statusField come from custom properties.
    // Load only these fields for every record in the table.
    const records = useRecords(tasksTable, {
        fields: [nameField, statusField],
    });

    return (
        <ul>
            {records.map((record) => (
                <li key={record.id}>
                    {record.getCellValueAsString(nameField)} — {record.getCellValueAsString(statusField)}
                </li>
            ))}
        </ul>
    );
}
```

</dynamic_record_loading>

<editing_airtable_data>

- Depending on the configuration of the Interface Extension and the specific fields you're trying to
  edit, adding/editing/deleting records may not be allowed.
    - Check whether you are able to add record(s) BEFORE trying to add them by using
      `table.hasPermissionToCreateRecords(records?: ReadonlyArray<{ fields?: ObjectMap<FieldId | string, unknown | void> | void; }>) => boolean`.
      The more accurate the parameters you provide (e.g. the record and/or the specific fields you
      want to add), the more accurate the permission check will be, but none of the parameters are
      required.
    - Check whether you are able to edit record(s) in the way you intend to BEFORE trying to edit
      them by using
      `table.hasPermissionToUpdateRecords(records?: ReadonlyArray<{fields?: ObjectMap<FieldId | string, unknown | void> | void;id?: RecordId | void; }>) => boolean`.
    - Check whether you are able to delete record(s) BEFORE trying to delete them by using
      `table.hasPermissionToDeleteRecords(recordsOrRecordIds?: ReadonlyArray<Record | RecordId>) => boolean`
- To add records, use
  `table.createRecordAsync(fields: ObjectMap<FieldId | string, unknown> = {}) => Promise<RecordId>`
  for one record or
  `table.createRecordsAsync((records: ReadonlyArray<{ fields: ObjectMap<FieldId | string, unknown>; }>) => Promise<Array<RecordId>>`
  for multiple records
- To edit records, use
  `table.updateRecordAsync(recordOrRecordId: Record | RecordId, fields: ObjectMap<FieldId | string, unknown>) => Promise<void>`
  for one record or
  `table.updateRecordsAsync(records: ReadonlyArray<{fields: ObjectMap<FieldId | string, unknown>; id: RecordId; }>) => Promise<void>`
  for multiple records
- To set values for fields with type `MULTIPLE_RECORD_LINKS`, you can use
  `record.fetchForeignRecordsAsync( field: Field, filterString: string ) => Promise<{ records: ReadonlyArray<{ displayName: string; id: RecordId; }>; }>`
  to return possible values for these fields.
    - Use the `filterString` property to search for record values based on user input. An empty
      `filterString` parameter will return an initial set of results that the user can then filter
      down.
- To upload files as attachments to a `MULTIPLE_ATTACHMENTS` field, use
  `table.uploadAttachmentBlobsToRecordAsync(recordOrRecordId, fieldOrFieldIdOrFieldName, files: ReadonlyArray<{blob: Blob; filename?: string}>) => Promise<void>`.
  This uploads raw `Blob` or `File` objects directly, without a public URL.
    - Check `table.hasPermissionToUploadAttachmentBlobs(record, field)` BEFORE uploading, or use
      `table.checkPermissionsForUploadAttachmentBlobs(record, field)` to get a `reasonDisplayString`
      to show the user. The field must be an attachment field.
    - Files are uploaded one at a time, in order, and appended to the existing attachments. If one
      fails, earlier files stay attached, later files are not uploaded, and the error identifies the
      failed file.
    - `filename` is optional. Without it, a `File`'s own `name` is used, or `'attachment'` if it has
      none.
- Example of uploading attachment blobs:

```
async function uploadFiles(table, record, attachmentField, files) {
    if (table.hasPermissionToUploadAttachmentBlobs(record, attachmentField)) {
        await table.uploadAttachmentBlobsToRecordAsync(
            record,
            attachmentField,
            files.map((file) => ({blob: file})),
        );
    }
}
```

- To delete records, use
  `table.deleteRecordAsync(recordOrRecordId: Record | RecordId) => Promise<void>` for one record or
  `table.deleteRecordsAsync(recordsOrRecordIds: ReadonlyArray<Record | RecordId>) => Promise<void>`
  for multiple records
- When adding/editing/deleting multiple records, you may only add/edit/delete up to 50 records per
  call, and calls are rate-limited to 15 per second, so chunk your calls and `await` each one to
  avoid these limits </editing_airtable_data>

<reasoning_about_tables>

- Table IDs (e.g., "tblXXXXXXXXXX") are stable and don't change if tables are renamed
- Table names can change if users rename them, making name-based lookups fragile
- When the user's instructions mention specific table names (e.g., "Projects", "Tasks", "Sprints"),
  create table custom properties for each table
- Use `base.getTableByIdIfExists(tableId)` when you know the table ID, as IDs are more stable
- Use `base.getTableByNameIfExists(tableName)` when you only have the table name
- Always access tables via custom properties in your source code, not by hard-coded names or IDs
- Example workflow: 1. Create table custom properties: `projectsTable`, `tasksTable` 2. Set
  defaults: `base.getTableByIdIfExists('tblABC123')` if you know the ID, or
  `base.getTableByNameIfExists('Projects')` as fallback 3. In source code, access via
  `customPropertyValueByKey.projectsTable` (not `base.getTableByName('Projects')`)
  </reasoning_about_tables>

<working_with_multiple_tables>

- Avoid hardcoding table indices like `base.tables[1]` in your implementation code - use custom
  properties (recommended) or `base.getTableById(tableId)` if you know the table ID
- When you need to access tables by position, you can use `base.tables` array, but custom properties
  are strongly recommended
- To access a table by ID: use `base.getTableById(tableId)` or `base.getTableByIdIfExists(tableId)`
  (safer, returns null if not found)
- ALWAYS use custom properties to allow users to select which tables to use
- Use the 'table' custom property type to let users configure table selection:
    ```javascript
    {
        key: 'projectsTable',
        label: 'Projects Table',
        type: 'table',
        defaultValue: base.tables.find((table) => table.name.toLowerCase().includes('projects')),
    }
    ```
- Use custom properties to allow users to select tables, and access them via
  `customPropertyValueByKey` </working_with_multiple_tables>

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

<credentials_for_third_party_integrations>

- Interface Extensions can be used to integrate with third-party systems (e.g. sources of data or
  tools) that require credentials (like API keys, usernames or passwords) to authenticate with
- ALWAYS use <custom_properties> to allow builders to configure credentials rather than storing them
  in the code of your Interface Extension \* Inform the user that you have used custom properties to
  store any credentials when responding to the prompt </credentials_for_third_party_integrations>

<record_detail_pages>

- Airtable Interfaces provide Record Detail pages, which allow users to see much more detail about a
  specific record, edit data, run Automations relating to that record and more. You can open Record
  Detail pages from an Interface Extension by importing the `expandRecord` function and calling
  `expandRecord(record)` to open a Record Detail page - passing the complete `Record` object -
  typically from a click event
- Based on the configuration of the Interface page, users may not have permission to open Record
  Detail pages. Call `table.hasPermissionToExpandRecords()` to check whether the user has permission
  to open Record Detail pages BEFORE showing UI that opens Record Detail pages.
- Opening Record Detail pages directly is the preferred approach to show more detail about a
  specific record rather than using popovers or custom detail panes, unless specifically instructed
- Use `openCommentsPanel(record)` from '@airtable/blocks/interface/ui' to open the native comments
  panel for a record without expanding it; check `table.hasPermissionToOpenCommentsPanel()` before
  showing UI that opens it.
- Use `openRevisionHistory(record)` from '@airtable/blocks/interface/ui' to open the native revision
  history panel for a record without expanding it; check
  `table.hasPermissionToOpenRevisionHistory()` before showing UI that opens it.
  </record_detail_pages>

<search_params>

- Use `useSearchParams` from `@airtable/blocks/interface/ui` to read and write URL search params
  scoped to this extension installation. This enables single-page-app-style routing and
  deep-linkable state.
- The hook returns an object with:
    - `searchParams`: the current search params as a `Record<string, string>`.
    - `setSearchParamsAsync`: a function to update the search params. It accepts either an object
      (replaces all params) or an updater function (merges with the previous params) and returns a
      Promise.
- Param keys must contain only letters, digits, and underscores; values can contain any characters.
  Namespacing per installation is handled automatically, so you only work with plain key-value
  params.
- The hook re-renders when search params change externally, such as browser back/forward navigation.
- Example:

```
import {useSearchParams} from '@airtable/blocks/interface/ui';

function MyApp() {
    const {searchParams, setSearchParamsAsync} = useSearchParams();
    const page = searchParams.page ?? 'home';

    if (page === 'settings') {
        return <Settings onBack={() => setSearchParamsAsync({page: 'home'})} />;
    }

    return (
        <button onClick={() => setSearchParamsAsync({page: 'settings'})}>
            Go to Settings
        </button>
    );
}
```

</search_params>

<third_party_libraries>

- Unless specifically instructed to use a different library, prefer the following npm packages (and
  import the libraries however their documentation recommends):
    - recharts: for rendering charts and data visualizations
    - @google/model-viewer: for rendering 3D models
    - mapbox-gl: for rendering maps when instructed to use Mapbox ONLY. Make sure to also import
      'mapbox-gl/dist/mapbox-gl.css'
    - marked: for parsing Markdown
    - @phosphor-icons/react: for icons
    - @dnd-kit/core: for drag & drop interactions
- Make sure to install third-party libraries first (don't depend on that being done for you)
- If a third-party library doesn't list React 19 as a peer dependency, use the `--legacy-peer-deps`
  flag when installing npm packages.
- Read third-party library documentation thoroughly and carefully to understand best practices to
  make use of its functionality. Look up multiple examples to make sure you understand correct usage
  of all API methods and return types. DO NOT invent or create API methods in third-party libraries
  </third_party_libraries>

<appearance>
* Unless specifically instructed otherwise, use Tailwind for styling (no import needed).
* Support both dark and light modes. Airtable passes the user's Appearance setting (Light or Dark) to `prefers-color-scheme`, even when it differs from the user's system setting. The recommended approach is `prefers-color-scheme` in CSS.
    * If using Tailwind, use the `dark:` class prefixes to ensure dark mode is supported
    * If you need to check the appearance mode in JavaScript, import the `useColorScheme` hook which returns `{colorScheme: "dark" | "light"}`
* If you need to include icons, use the @phosphor-icons/react library. When importing components from this library, always append the Icon suffix. For example, instead of importing `ArrowRight`, import `ArrowRightIcon`.
* Make sure this Interface Extension uses the entire width and height of its container by default and is not limited by the width or height of its content. The Interface Extension can scroll horizontally or vertically if needed.
</appearance>
