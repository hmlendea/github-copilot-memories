# Interaction Testing

## Forms And Validation

- Select labelled controls and use `fill()`, `check()`, `uncheck()` and `selectOption()` for native elements. For custom comboboxes, operate the exposed combobox/listbox/options rather than calling a native-select API.
- Use `pressSequentially()` only when individual keyboard events are the contract, including editors or typeahead controls. `fill()` sets the value but does not generate the complete key-event sequence.
- Exercise blur or submission when validation depends on it. Check native validity separately from application messages; browser-localised validation prose is not universally stable.
- For dependent fields and autocomplete, await the relevant response and resulting options; verify that a selected value, not merely entered text, is submitted.
- Use the required machine format for native date/time inputs. Operate custom date selectors via their visible interface; do not modify concealed fields to bypass the user journey.
- Verify conditional fields, required/invalid values, duplicate submission prevention, server validation and general service errors. Assert both the visible result and absence of prohibited persistence.
- For multi-stage forms, verify validation at each stage, previous-stage navigation, retained values, cancellation and reset semantics.

## Search, Filters And Pagination

- Prepare records that differ by each filter dimension and include one that the filter excludes. Identify results by stable domain identity; assert membership and exclusion, and order only when the contract specifies it.
- For debounced input or suggestions, observe the request for the final term and the rendered result. Use controlled time or deferred responses to verify superseded results do not replace newer ones. Test loading, zero results and service errors as distinct states.
- Verify filter composition, clearing, date boundaries and pagination reset when criteria change. Check next/previous controls, result counts or facets where contractual, and verify state restoration via a shared URL or browser history when supported.

## Record Operations

- Provision an isolated record for reads, edits and deletions. Exercise creation via its visible interface when creation is the contract; verify the exact record and persisted values after reload or via an authorised API.
- For edits, confirm changed fields and preserved fields. For deletion, verify cancellation, confirmation, absence of the selected record after reload and preservation of unaffected records.
- Exercise selection, partial results and preservation of unaffected records when bulk operations permit partial success. For optimistic changes, observe provisional state, successful reconciliation and restoration after a declined request; a transient notification alone does not establish persistence.

## File Selection And Upload

1. Use `locator.setInputFiles()` with a fixture file or an in-memory object containing `name`, `mimeType` and `buffer`. Use genuinely valid format content when the application parses it.
2. For a dynamic native chooser, register `waitForEvent('filechooser')` prior to the action and supply files via that chooser.
3. Test individual and multiple selection, clearing via `setInputFiles([])`, count/size/type boundaries, image dimensions and previews where relevant.
4. Treat `accept` as a file-dialog filter, not server validation. `setInputFiles()` can bypass that filter; verify application and server rejection independently.
5. Exercise progress, cancellation, transport interruption and retry with controlled responses. Verify that cancelled or declined uploads do not create completed records.
6. Selecting files via a concealed input does not test a drop-zone event handler. For that contract, create a real browser `DataTransfer` object with files and simulate the required events, explicitly labelling the simulation.

## Downloads

- Register the download promise prior to the action. Check `suggestedFilename()` and `failure()`, then inspect content with `createReadStream()` or save to `testInfo.outputPath()`.
- Do not construct an unrestricted destination from a server-provided filename. Use a controlled destination and verify the suggested name separately.
- Read or save the download prior to context teardown; temporary downloads are deleted when the context closes. Remote connections may not support `download.path()`, so prefer a stream or `saveAs()`.
- Assert the file's relevant content and format, not merely existence or non-zero size. Verify relevant response headers and authenticated access when those are part of the contract.
- Capture each expected download separately when one action produces several files. Preserve evidence in isolated destinations and delete only files created by the test.

## Drag Operations And Canvas

- Prefer `dragTo()` for supported element-to-element interaction. Use bounded mouse movement with intermediate steps only when a custom interaction requires that sequence.
- Obtain a current `boundingBox()` for coordinate operations and explicitly address an absent box. Derive coordinates from the element rather than the host screen.
- Assert resulting order, destination, coordinates and persistence, plus undo when supported. A dispatched drop event alone does not prove successful state transition.
- Verify keyboard alternatives for reordering. Synthetic drag/touch events exercise event handlers, not native device interaction; consult [Browser Interfaces](browser-interfaces.md).
- Canvas and WebGL tests require stable dimensions, assets, time and animation state. Capture the relevant canvas with `toHaveScreenshot()` and inspect semantic companion controls or documented state where available.
- Test charts via accessible labels, legends and resulting values; use pixel sampling only for an explicit pixel contract. A populated canvas or increasing score alone may not identify the intended result.
- Record GPU, graphics backend and browser support. Do not silently substitute a software renderer when the contract depends on hardware rendering.
- Do not expose private production globals solely to obtain a convenient assertion. Use a documented test harness for deterministic animation frames and label its reduced integration scope.
