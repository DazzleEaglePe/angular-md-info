---
description: 'Rules to avoid common mistakes when generating Angular 20 code: compile errors, runtime injection errors, hallucinated APIs, memory leaks and silent type-safety holes. Includes a self-check to run before answering.'
applyTo: '**/*.ts,**/*.html'
---

# Angular 20: avoid mistakes in generated code

Applies together with `angular20.instructions.md` (conventions). This file is about **not shipping broken or risky code**.

## 0. Before writing code

- Read the surrounding files first. Match the existing style, folder layout, naming and patterns of the project.
- Make the smallest change that solves the request. Do not refactor, rename or delete code that was not asked for.
- **Never invent APIs.** If you are not sure an API, option or import exists in Angular 20, check https://v20.angular.dev or the installed `node_modules/@angular/*` typings. Say so when you could not verify.
- Do not use anything that only exists in Angular 21/22 (Signal Forms, `@Service`, OnPush as default). Experimental APIs (`resource`, `rxResource`, `httpResource`) need explicit approval.
- Output complete, compilable code: every import, every entry in `imports: []`, every provider.

## 1. Errors that break the build

| Mistake | Rule |
|---|---|
| Template uses a component, directive or pipe that is not in the component's `imports` | Add it to `imports: []`. Unknown element or pipe errors come from this. Do not import `CommonModule`. |
| `@for` without `track` | `track` is mandatory: `@for (x of xs(); track x.id)`. Track by a stable unique id, not by index, unless the list never reorders. |
| Reading a signal without calling it | In TS and templates use `count()`, not `count`. |
| Writing to a signal that is an `input()` | Inputs are read-only. Use `model()` for two-way, or a local `linkedSignal`. |
| Passing `null`/`undefined` to a strict input | Respect `strictTemplates`: types must match, use `input<T | undefined>()` when optional. |
| `*ngIf`, `*ngFor`, `*ngSwitch`, `[ngClass]`, `[ngStyle]` | Deprecated or discouraged. Use `@if`, `@for`, `@switch`, `[class.x]`, `[style.x]`. |
| `standalone: true` in the decorator, `NgModule` for new code | Not needed. Standalone is the default. |
| Importing from internal paths (`@angular/core/src/...`) | Import only from public entry points. |

## 2. Errors that fail at runtime

- **`inject()` outside an injection context** (NG0203). Call it only in a field initializer, the constructor or a factory, never inside methods, callbacks or `subscribe` handlers. If you need it later, store the result in a field or pass `Injector` / `DestroyRef`.
- **`input()`, `output()`, `model()`, `viewChild()` only as class field initializers.** Never inside methods.
- **Missing provider** (NullInjectorError). `HttpClient` needs `provideHttpClient(...)` in `app.config.ts`; router needs `provideRouter(...)`. Do not add providers in random places; use the app config or `providedIn: 'root'`.
- **Writing signals inside `computed()`** is forbidden. `computed` must be pure. Use `effect` only for side effects and `linkedSignal` for derived writable state.
- **Do not use `effect()` to copy one signal into another.** Use `computed()` or `linkedSignal()`.
- **`ExpressionChangedAfterItHasBeenChecked`**: do not change state inside lifecycle hooks or getters that feed the same template pass. Move the change to the source (signal) instead.
- **Browser globals** (`window`, `document`, `localStorage`) break SSR and tests. Inject `DOCUMENT` or a wrapper service.
- **Never mix `[(ngModel)]` and `formControl` / `formControlName`** on the same element.

## 3. Memory leaks and async

- Every `subscribe()` needs a lifecycle: `takeUntilDestroyed()` (call it in an injection context, or pass `DestroyRef`), the `async` pipe, or `toSignal()`.
- No nested `subscribe()`. Compose with `switchMap`, `mergeMap`, `concatMap` or `exhaustMap` (choose deliberately).
- Every HTTP call handles errors (`catchError`) and exposes an error and loading state to the UI. Never swallow errors silently or leave an empty `catch`.
- `async` / `await` only. Do not mix with `.then()`. No floating promises.
- Do not call `HttpClient` directly from components when a service fits.

## 4. Type safety: do not silence the compiler

- No `any`. Use `unknown` and narrow it. No `as` casts or `!` non-null assertions just to make an error disappear; fix the type or handle `null`.
- Declare return types on public methods and exported functions.
- Use typed Reactive Forms: `inject(NonNullableFormBuilder)` and typed `FormGroup` / `FormControl`. Do not use `UntypedFormGroup`.
- Immutable updates on signals: `items.update(list => [...list, item])`. Never mutate the array or object inside a signal; never use `.mutate()`.
- Do not use `// @ts-ignore`, `// @ts-expect-error` or `eslint-disable` to hide problems unless asked, and explain why.

## 5. Security-sensitive mistakes

- Never `bypassSecurityTrust*` with user input. No `[innerHTML]` with unsanitized data.
- No secrets, tokens or keys in `environment.ts` or in source.
- Attach auth in one `HttpInterceptorFn`, not per request. Protect routes with functional guards.
- Validate and encode user input before using it in URLs or queries.

## 6. Tests (when writing or changing them)

- Use the test runner already configured in the project (Karma/Jasmine is the default in Angular 20 unless the project changed it).
- Standalone components go in `TestBed.configureTestingModule({ imports: [MyComponent] })`.
- Signal inputs cannot be assigned directly: use `fixture.componentRef.setInput('name', value)`.
- Await stability with `await fixture.whenStable()`. Do not rely on arbitrary `setTimeout`.
- Test behavior, not implementation. No tests that only assert mocks.

## 7. Self-check before answering

Run through this list silently and fix anything that fails:

1. Does every template symbol appear in `imports`? Are all imports used and resolvable?
2. Are signals called with `()` everywhere? Does every `@for` have `track`?
3. Is every `inject()` / `input()` / `output()` in a valid place?
4. Does every subscription have a cleanup path? Are errors handled?
5. Any `any`, `!`, `as` or ts-ignore added only to silence errors?
6. Any API I am not 100% sure exists in Angular 20?
7. Did I change only what was asked, in the project's style?
8. If tools are available, run the project's build, lint and tests (for example `ng build`, `ng lint`, `ng test`) and report the real result. If I could not run them, say so. Never claim they pass without running them.
