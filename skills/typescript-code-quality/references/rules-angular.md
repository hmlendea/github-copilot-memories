# TypeScript Rules: Angular

One directive per TypeScript rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Delete Angular lifecycle methods with a vacant body (`ngOnInit(): void {}`), together with the corresponding interface implementation.
- Never set `standalone: false` in a component, directive, or pipe decorator; use standalone declarations instead of `NgModule` declarations.
- Never alias input bindings (`@Input('alias')`, `input({ alias })`); name the property after its public binding.
- Implement Angular lifecycle methods only in classes where the framework invokes them; never place view hooks (`ngAfterViewInit`, `ngAfterContentInit`) in services (`@Injectable`) or pipes (`@Pipe`).
- Never alias output bindings (`@Output('alias')`, `output({ alias })`); name the property after its public binding.
- Declare component and directive inputs on class members (`@Input()`, `input()`), never via the `inputs` metadata property.
- Never name output bindings after standard DOM events (`click`, `change`, `blur`).
- Never name an output binding `on` or prefix it with `on` (`onChange`); name the event itself (`valueChange`).
- Declare component and directive outputs on class members (`@Output()`, `output()`), never via the `outputs` metadata property.
- Implement the corresponding lifecycle interface (`OnInit` for `ngOnInit`, `OnDestroy` for `ngOnDestroy`) for every lifecycle method an Angular class defines.
- Implement the `PipeTransform` interface in every Angular pipe.
