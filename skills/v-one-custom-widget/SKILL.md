---
name: v-one-custom-widget
description: 'Build, review, or refactor V-One custom widgets. Use when working on public-config.ts, public-widget.ts, widget/settings components, Formly settings, dynamic-data fields, actions, events, local app.config.ts simulation, or deciding how widget data should be modeled for low-code flexibility.'
argument-hint: 'Describe the widget, its data shape, what should be configurable, and what may come from runtime context'
user-invocable: true
---

# V-One Custom Widget

Use this skill for end-to-end V-One custom widget work, not just data modeling.

This skill covers:

- widget structure and required files
- `v-builder-config.json` defaults and variants
- `public-config.ts` design
- `public-widget.ts` registration
- widget, settings, and action form components
- low-code-friendly data modeling
- dynamic-data usage
- local simulation in `app.config.ts`
- validation and completion checks

The goal is to keep the skill smaller than the full instruction document while preserving the important rules and the decision-making that tends to go missing during implementation.

## Core Non-Negotiables

- Do not guess V-One types, interfaces, tokens, or helper APIs. Import them from `@v-one/canvas`.
- `public-config.ts` must remain JSON-serializable and safe for web-worker execution. Do not use DOM APIs, `window`, or `document` there.
- `public-widget.ts` is where web components are created and returned.
- Widget components extend `BaseCanvasComponent`.
- Custom settings components extend `BaseCanvasSettingsComponent`.
- Custom action forms extend `BaseActionSettingsComponent`.
- Prefer `settingsFormlyConfig` unless the UI genuinely needs a custom settings component.
- Treat the widget as an embedded builder primitive, not a standalone page, app, or dashboard.
- The widget must have a narrow, defensible job. If the ask is really a multi-surface workflow, split it into resources, queries, actions, and smaller widgets instead.
- Default to builder-configured styling and configurable labels. Avoid hardcoded business copy, names, visual branding, and large decorative layouts unless the widget's core capability truly requires them.

## When To Use

- Creating a new V-One widget from scratch
- Refactoring an existing widget that is too rigid or developer-shaped
- Reviewing `public-config.ts` and deciding whether the settings model is correct
- Choosing between plain Formly fields, dynamic-data fields, repeaters, Monaco, or custom settings UI
- Adding or reviewing widget events, widget actions, import/export logic, or local development simulation

## Widget File Responsibilities

### `public-widget.ts`

Use this file to create and return web components.

Return:

- `widget` for the main widget component
- `settings` only if you have a custom settings component
- `actionsCustomForm` only if an action needs a custom action form component

### `public-config.ts`

Use this file for the widget contract and builder configuration.

Do not treat `public-config.ts` as the source of truth for a newly created node's default data. Widget creation defaults belong in `v-builder-config.json` under `initialValue` (and per-variant `initialValue` when variants are used).

Typical contents:

- `settingsFormlyConfig`
- `settingsSchema`
- `widgetEvents`
- `widgetActions`
- `queryParamFormlyConfig`
- `additionalSettingsFieldsToResolve`
- `initialWidthPx`
- `initialHeightPx`
- optional `showCustomSettingsComponent`
- optional `widgetMigration`
- optional `exportWidget` and `importWidget`
- optional style exclusions

### `v-builder-config.json`

Use this file for widget picker metadata and initial node values.

This is where the widget's default node payload should be defined.

Use `initialValue` for the default widget option and variant-level `initialValue` for any variant-specific defaults.

Typical uses of `initialValue`:

- default `data` values
- default `styles`
- default `events`
- default node `name`
- default `editorState`

Rules:

- if a new widget instance should start with a value, put it in `v-builder-config.json` `initialValue`
- if variants should start differently, give each variant its own `initialValue`
- keep `initialValue.data` aligned with the contract defined in `public-config.ts`
- do not rely on Formly field `defaultValue` as the primary source of node creation defaults
- use Formly `defaultValue` only when it genuinely belongs to form behavior, not as a substitute for widget initial state

### `settingsSchema`

Use a valid JSON Schema document here.

`settingsSchema` is used for two things:

- validating resolved settings for widget nodes at runtime
- providing machine-readable metadata that Builder can inspect without rendering the settings form

Rules:

- treat it as the canonical runtime contract for widget settings
- keep it aligned with `settingsFormlyConfig`
- include the fields the widget actually expects after resolution and normalization
- prefer explicit object/property definitions over vague catch-all schemas when the contract is known

If a field can contain a dynamic expression, the resolved value still needs to satisfy the schema the widget expects.

### `widget.component.ts`

Use this file for runtime behavior and rendering.

Important base component capabilities:

- `settings$` for resolved settings
- `unresolvedSettings$` for raw settings
- `state$` for ephemeral runtime state
- `nodeId` and `runtimeNodeId`
- `canvasUtils` for node updates
- `eventsUtils` for event dispatch and action registration
- `setState()` and `setQueryParams()` where needed

Styling rule:

- style the widget inside the widget component, not in global `styles.css`

Reason:

- the widget and any custom settings component are bundled separately
- global app-level `styles.css` is not a reliable delivery mechanism for widget or settings styling in Builder

Implication:

- widget UI styles should live with the widget component
- custom settings styles should live with the settings component
- if both need similar styling, duplicate the small shared rules intentionally or move to a component-local shared pattern, but do not rely on global stylesheet inclusion

### Theme Consumption Rules

Custom widgets should consume configured widget styles through the widget-facing base APIs.

Use the lightest mechanism that fits the requirement:

1. **`viewportStyles$` for active configured styles**
	- If the widget needs the styles configured for the active viewport, use `viewportStyles$` from `BaseComponent` / `BaseCanvasComponent`.
	- Treat this as the primary source for the current effective widget style configuration.
2. **`styles$` for multi-viewport awareness**
	- If the widget needs to inspect or transform all stored viewport styles, use `styles$`.
	- This is usually secondary; most widgets should not need it.
3. **Public runtime utilities only when needed**
	- If the widget needs runtime behavior from the documented utility surface, use tokens exported from `@v-one/canvas` such as `RUNTIME_UTILS`.
	- Do not infer styling from undocumented or non-widget-facing APIs.

Rules:

- do not hardcode a branded light theme and then bolt on dark mode later
- do not treat theme awareness as a large custom settings surface unless the widget genuinely exposes author-controlled style overrides
- keep the widget visually correct under both default and customized configured styles
- if the widget needs style overrides, define a small, defensible override surface and let configured node styles do the rest

Practical guidance:

- use `viewportStyles$` to read configured colors, spacing, borders, radius, sizing, typography, or other active viewport-specific style values
- map `viewportStyles$` into the widget's internal presentation through classes, inline styles, or component-local CSS variables when useful
- use `styles$` only when you need cross-viewport inspection or advanced responsive behavior
- do not invent a separate abstract "theme token" layer unless the widget itself genuinely needs one internally
- keep the styling model layered: configured node styles first, widget defaults second, author-provided overrides last

Current repo examples:

- `styles$` and `viewportStyles$` are exposed by `BaseComponent`
- utility tokens should come from `@v-one/canvas`

### `settings.component.ts`

Only add this when Formly is not enough.

Important base settings capabilities:

- `canvasNode$` as the source of truth
- `canvasUtils.updateNodePartially()` for persisting changes
- `contextIds$` when working with dynamic data

Styling rule:

- style custom settings inside the settings component itself
- do not assume widget styles or global `styles.css` will be present for the separately bundled settings output

### `app.config.ts`

Use this for local simulation.

Typical simulation needs:

- `GET_CANVAS_NODE_BY_ID`
- `GET_CANVAS_NODE_SETTINGS`
- `CANVAS_UTILS`
- style and event providers if the widget depends on them
- RuntimeUtils stubs for functions such as content-loading registration when required by typings
- style simulation when the widget depends on configured widget styles

If the widget is style-aware, local simulation should provide enough style state to exercise realistic configured styling paths.

At minimum, simulate:

- `GET_CANVAS_NODE_STYLE`
- `GET_CANVAS_NODE_VIEWPORT_STYLE`

And if the widget also depends on documented runtime utilities, simulate those through the public tokens exposed by `@v-one/canvas`.

## Recommended Workflow

### Step 1. Define The Widget Contract

Before writing UI code, define:

- what settings the author configures
- what events the widget emits
- what actions the widget exposes
- what runtime data may be bound dynamically
- whether data is authored directly or supplied from another source

If these are unclear, the widget will usually become overfitted and JSON-heavy.

### Step 1.5 Define The Atomic Boundary

Before designing settings or rendering, write down the widget's boundary in one sentence:

- "This widget exists to do X, and not to do Y."

Then validate it against these tests:

1. **Single-purpose test**
	- The widget should own one capability or decision surface, not a full business flow.
2. **Embeddable test**
	- It should still feel correct inside a form, modal, tab, side panel, list item, or dashboard card.
3. **Built-in gap test**
	- It should solve something that current built-in widgets cannot do cleanly by composition alone.
4. **No page-shell test**
	- It should not need hero sections, app headers, navigation, KPI strips, or dashboard summaries to make sense.
5. **Optional-metadata test**
	- If surrounding metadata is removed, the widget should still remain coherent and useful.

If the concept fails these tests, redesign it as:

- a smaller atomic widget
- a builder template composed from existing widgets
- a resource or workflow pattern rather than a new widget

### Step 2. Choose The Right Settings Pattern

For each field or group, decide whether it is:

- a static scalar
- a dynamic expression
- an authored array
- a dynamic array of objects
- an advanced free-form payload

Then choose the simplest fitting UI:

1. structured Formly fields
2. dynamic-data Formly fields
3. repeaters for authored arrays
4. custom settings component for compound mapping workflows
5. Monaco only as an advanced escape hatch

### Step 3. Build `public-config.ts` First

Start with the configuration model before implementing rendering.

This forces clarity on:

- input shape
- authoring experience
- validation surface
- runtime contract
- what must be resolved dynamically

Then define matching defaults in `v-builder-config.json` `initialValue` so a newly created widget instance starts from a valid contract.

### Step 4. Implement Widget Runtime Logic

Subscribe to the resolved settings the widget actually needs.

Common runtime tasks:

- parse settings into a render model
- register widget actions with `eventsUtils.registerAction`
- dispatch events with `eventsUtils.dispatchEvent`
- store ephemeral selection or UI state in `state$`
- validate and normalize incoming data defensively

### Step 5. Add Custom Settings UI Only If Needed

If Formly becomes awkward, move the complex part into a custom settings component instead of forcing the entire experience through raw JSON.

### Step 6. Simulate Locally And Validate

Use `app.config.ts` and `app.component.ts` to test widget behavior and settings interaction together.

## Data Modeling Rules

This is the area most likely to be under-specified.

## Atomic Widget Modeling Rules

This is the area most likely to drift into "mini app" thinking.

### Design The Capability, Not The Demo

Model the widget around the minimum runtime contract needed for its capability.

Good examples:

- availability slot picker: available slots, selection mode, resource/date controls, selected slot payload
- payment checkout: amount, currency, payer reference, provider state, result events
- label printer: print payload, template selection, printer target, job status

Avoid modeling the surrounding business experience into the widget itself.

Bad examples:

- a booking app screen with resource profiles, branch banners, summary cards, and business-specific chips
- an operations dashboard wrapped around a simple picker
- a widget that assumes one domain such as clinic, salon, warehouse, or property management unless that specialization is explicitly the product

### Prefer Generic Inputs Over Domain-Specific Fields

When the widget consumes dynamic records or options, prefer generic source-plus-mapping settings instead of domain-shaped hardcoding.

Prefer:

- `itemsSource`, `labelKey`, `valueKey`, `subtitleKey`, `disabledKey`, `metadataKey`

Over:

- `doctorName`, `branchName`, `serviceName`, `roomLabel`

Use domain-shaped fields only when the widget's capability is intentionally domain-specific and the specialization is part of the product contract.

### Keep Styling Configurable, Not Authored Into The Identity

Do not turn visual styling into the main personality of the widget.

Rules:

- prefer component-local CSS that consumes tokens or CSS variables
- keep spacing, radius, color, border, and shadow adaptable
- avoid hardcoded showcase styling in prompts, contracts, or demo configs
- avoid requiring decorative sections just to make the widget look "complete"

The widget should still read correctly when rendered with plain neutral styling.

### Dynamic Expressions And Bindable Values

If a field is expected to accept runtime-bound data or expressions, do not default to plain `input`.

Use:

- `dynamic-data-input` for string, number-like, object, or array expressions
- `dynamic-data-checkbox` for bindable booleans

Typical dynamic fields:

- title and subtitle
- URLs and query inputs
- helper text and templated labels
- object payloads from context
- arrays from context, such as rows, cells, options, records, or cards

Rule:

- If the author should be able to use `{{...}}`, the field should usually be a dynamic-data field.

Important value-shape rule:

- `dynamic-data-input` stores a string value that may be either plain text or a dynamic data expression string
- if the intended resolved value is a string literal, plain text is valid
- if the intended resolved value is a non-string type such as array, object, number, or boolean, the value should normally be expressed as a `{{...}}` expression that resolves to that type

Examples:

- string literal: `some string`
- string expression: `{{user.name}}`
- number expression: `{{42}}` or `{{order.total}}`
- boolean expression: `{{form.valid}}`
- array expression: `{{[1, 2, 3]}}` or `{{response.data}}`
- object expression: `{{({ label: user.name, id: user.id })}}` or `{{selectedRecord}}`

Practical implication:

- do not model `dynamic-data-input` as if it directly stores typed JSON values
- it stores a string, and V-One resolves that string into the runtime value
- choose the field's validation and `settingsSchema` based on the resolved value type the widget expects, not just the raw stored string

### Authored Structured Arrays

If the author is manually building repeated items inside the builder, prefer repeaters over raw JSON.

Use:

- `list-repeat` for simple repeated items
- `sortable-list-repeat` when order matters

Examples:

- static options
- status badges
- tabs
- manually-authored columns
- curated actions

### Dynamic Arrays Of Objects

If the widget accepts an array from runtime data, do not hardcode the object keys unless the upstream contract is intentionally fixed.

Model the widget as:

- one source field
- separate mapping fields for the keys the widget needs

Typical mapping fields:

- id key
- label key
- value key
- subtitle key
- description key
- group key
- color key
- icon key
- disabled key
- selected key
- parent key
- children key

Examples:

- select-like widgets: `optionsSource`, `labelKey`, `valueKey`, optional `groupKey`, optional `disabledKey`
- chart-like widgets: `seriesSource`, `xKey`, `yKey`, optional `groupKey`
- table-like widgets: `rowsSource` plus authored column definitions that point to record keys
- matrix-like widgets: row source, column source, cell source, and mapping keys rather than hardcoded field names

Rule:

- If the widget extracts fields from dynamic records, expose those mappings as settings.

### Monaco JSON Is Not The Default

Use `monaco-editor` only when one of these is true:

- the value is truly free-form
- the field is intentionally an advanced developer escape hatch
- the widget edits a schema, template, or payload that cannot be modeled well with structured controls
- a structured UI would be more misleading than helpful

Do not use Monaco as the default for:

- normal low-code business data
- predictable arrays of objects
- bindable runtime values that should expose field mapping

Rule:

- If structure can guide the author well, prefer structure over raw JSON.

## Formly Input Selection Guide

Use the built-in V-One Formly types deliberately.

### Plain Basics

Use plain `input`, `checkbox`, and similar base controls when values are intentionally static.

Good examples:

- cosmetic toggles
- fallback strings
- static thresholds
- fixed size or spacing defaults

### Dynamic Data Controls

Use:

- `dynamic-data-input`
- `dynamic-data-checkbox`

Use them when the value should be runtime-resolved through V-One context.

Remember:

- `dynamic-data-input` accepts a string that may contain one or more dynamic expressions
- arrays / objects / numbers / booleans should usually be represented via `{{...}}` so the resolved value has the expected type
- plain strings can remain plain strings when no expression is needed

If a field uses dynamic expressions, add it to `additionalSettingsFieldsToResolve`.

### Monaco Editor

Use `monaco-editor` for advanced template, schema, code-like, or escape-hatch editing.

### File Input

Use `file` when the author needs to upload or attach a file-like asset.

### Select Control

Use `v-one-select` when the widget needs a builder-side choice from known options.

If the runtime data source is dynamic, pair the source binding with configurable key mapping instead of hardcoding option structure.

### Button Toggle

Use `button-toggle` for compact mutually-exclusive visual choices.

### Icon Picker

Use `icon-picker` when an icon is part of the builder configuration.

### Repeaters

Use:

- `list-repeat`
- `sortable-list-repeat`

for structured authored arrays.

### Popover Settings Group

Use `v-one-popover` when advanced fields should be grouped behind a lighter primary settings surface.

### Autocomplete

Use `autocomplete` when the author needs a searchable async lookup.

### Color Picker

Use `color-picker` for author-selected colors.

## Custom Settings Components

Move to a custom settings component when the author needs interaction design rather than just fields.

Good reasons:

- compound mapping UI
- previews while configuring data mappings
- dynamic key pickers derived from sample or bound data
- nested editing flows that are awkward in plain Formly
- using `openDynamicDataPopover$` with richer interaction

When using custom settings:

- use `canvasNode$` as the source of truth
- persist via `canvasUtils.updateNodePartially()`
- use `contextIds$` when presenting dynamic-data choices
- if you store expressions, ensure those fields are resolved through `additionalSettingsFieldsToResolve`

## Custom Action Forms

If a widget action needs more than a trivial Formly config, use a custom action settings component.

Requirements:

- extend `BaseActionSettingsComponent`
- call `this.onValueChange({ value, isValid })` whenever the value or validity changes
- register the component in `public-widget.ts` under `actionsCustomForm`

## Widget Actions And Events

### Widget Events

Define events in `public-config.ts` with clear payload schemas.

Events should be:

- meaningful to downstream workflows
- based on runtime behavior the widget can actually emit
- shaped consistently with what `dispatchEvent()` will send

### Widget Actions

Choose between:

- widget-dependent actions handled by the widget instance
- non-widget-dependent actions handled in config

When actions accept bindable fields, include `additionalFieldsToResolve` for those fields.

If an action accepts structured options, define `actionInputSchema` on the action.

`actionInputSchema` is used for two things:

- validating resolved action options before execution
- exposing machine-readable metadata so Builder and agents can understand the action contract

Example:

```typescript
widgetActions: [
	{
		label: 'Open Item',
		id: 'openItem',
		getForm: () => [
			{ key: 'itemId', type: 'input', props: { label: 'Item ID', required: true } },
		],
		actionInputSchema: {
			type: 'object',
			properties: {
				itemId: { type: 'string' },
			},
			required: ['itemId'],
		},
	},
]
```

Framework-managed fields are merged automatically and should not be redundantly modeled as part of the user-authored form contract.

Examples:

- `showLoading`
- for widget-dependent actions, `nodeIds` and `autoSelectAll`

Rules:

- schema the user-authored action options, not framework-managed fields
- keep `getForm`, `actionInputSchema`, and runtime handler expectations aligned
- if an action field is dynamically resolved, pair `additionalFieldsToResolve` with an `actionInputSchema` that matches the resolved shape

## Local Development Simulation

When testing locally, simulate enough of the platform that widget and settings behavior are realistic.

Useful practices:

- keep a shared node state
- wire both widget and settings to the same simulated node
- return resolved settings from `GET_CANVAS_NODE_SETTINGS`
- add any required runtime or event stubs for current SDK typings

## Common Failure Modes

- using plain `input` for fields that are supposed to accept dynamic bindings
- adding fields to `additionalSettingsFieldsToResolve` but not giving the author a dynamic-data UI
- hardcoding object keys for dynamic option or record arrays
- putting widget creation defaults in Formly `defaultValue` instead of `v-builder-config.json` `initialValue`
- using Monaco because it was faster, not because it was correct
- building widget parsing around one sample JSON shape instead of configurable mappings
- pushing complex settings UX into raw JSON instead of a custom settings component
- putting widget or settings styling in global `styles.css` and assuming it will be bundled into the exported web components
- using DOM APIs in `public-config.ts`
- guessing `@v-one/canvas` types or helper names
- designing a widget like a standalone app screen with page headers, summary strips, branded sections, or dashboard cards
- hardcoding sample business semantics such as fake person names, branches, service labels, room names, or workflow-specific chips into the core widget contract
- treating optional metadata as required layout structure
- solving an entire business workflow inside one widget instead of defining a smaller capability boundary
- making the widget look good only in one showcase layout, while it breaks conceptually when embedded in a smaller surface

## Completion Checks

The widget work is not complete until all of these are true:

- the widget contract is clear in `public-config.ts`
- `v-builder-config.json` `initialValue` is present and aligned with the widget contract
- `settingsSchema` is a valid JSON Schema and matches the actual resolved settings contract
- bindable fields use dynamic-data controls or a custom dynamic-data UI
- authored arrays use repeaters unless Monaco is clearly justified
- dynamic arrays expose source-plus-key-mapping configuration when shape flexibility matters
- `additionalSettingsFieldsToResolve` includes every field that may contain dynamic expressions
- action contracts use `actionInputSchema` when structured action options need validation or machine-readable metadata
- custom settings or action components are only used where they add real value
- widget and custom settings styling lives in their respective components instead of relying on global stylesheet bundling
- local simulation is good enough to exercise the chosen widget contract
- the final configuration feels usable to a low-code author without requiring them to reverse-engineer the code
- the widget has a clear atomic boundary and a one-sentence explanation of what it does not own
- the widget still makes sense when embedded in a larger builder composition rather than presented as a page
- the widget does something meaningfully harder than what existing built-in widgets can already compose cleanly
- sample data and demo copy are optional scaffolding, not part of the runtime contract
- if styling is stripped back to neutral tokens, the widget still has a coherent information hierarchy

## Output Expectations

When using this skill, produce:

- the recommended widget contract
- the recommended settings model
- field-type choices with reasoning
- the list of fields that need runtime resolution
- any source-plus-key-mapping fields needed for dynamic arrays
- any justification for keeping Monaco as an advanced fallback
- the widget's atomic boundary statement
- a short note explaining why this should be a custom widget instead of a composition of current built-ins

If editing code, apply these rules directly in the widget's `public-config.ts`, `public-widget.ts`, widget component, settings component, and local dev simulation.