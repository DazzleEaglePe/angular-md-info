---
description: 'Angular 20 architecture and code-quality rules, derived from the official Angular 20.3 documentation. Read before writing or changing any code.'
applyTo: '**/*.ts,**/*.html,**/*.css,**/*.scss'
---

# Angular 20: architecture and code quality

Source: official Angular 20.3 docs (`angular/angular` tag 20.3.15, `adev/src/content`: style guide, best practices, and the components, templates, signals, DI, routing, forms, HTTP, testing, SSR guides).
Companion files: `angular20.instructions.md` (conventions and version limits) and `angular20-error-prevention.instructions.md` (mistakes to avoid).

## 0. Precedence and version

1. **The existing project wins.** The docs say their style rules are recommendations and that consistency within a file beats the guide. If the codebase uses another convention (file suffixes, folder layout, selector prefix), follow the codebase.
2. **Angular 20 only.** Do not use Angular 21/22 features (Signal Forms, `@Service`, OnPush as default).
3. **Stability labels in the v20 docs:**
   - `resource()` and `httpResource()`: experimental. Do not use without team approval.
   - Router View Transitions (`withViewTransitions`): developer preview.
   - Zoneless: stable from 20.2 (developer preview in 20.0).
   - Vitest unit-test runner: experimental. The default runner is Karma + Jasmine.

## 1. Project structure and file naming

- All UI code (TS, HTML, styles) lives in `src/`. Config and scripts live outside `src/`.
- The app bootstraps in `src/main.ts`.
- **Organize by feature area**, with nested folders. **Never organize by code type** (no `components/`, `directives/`, `services/` folders). Split a folder when it gets hard to navigate.
- Keep a component's files together and with the same base name: `user-profile.ts`, `user-profile.html`, `user-profile.css`. Extra styles add a word: `user-profile-settings.css`.
- Unit tests sit next to the code they test: `user-profile.spec.ts`. Integration specs go in a tests folder. No single catch-all `tests/` folder for unit tests.
- **One concept per file.** Usually one component, directive or service. Several are fine only if small and part of one concept. When in doubt, make smaller files.
- File names: lowercase, words separated by hyphens, matching the class inside. If a file holds several main identifiers, name it for the shared theme. No `helpers.ts`, `utils.ts`, `common.ts`.
- Suffix convention: the v20 style guide uses names without suffix (`user-profile.ts`). Older projects use `user-profile.component.ts` / `.service.ts`. Keep whichever the project already uses.
- Routes go in `*.routes.ts` (default `src/app/app.routes.ts`). App providers go in `app.config.ts`.

```
src/
├─ main.ts
├─ app/
│  ├─ app.config.ts
│  ├─ app.routes.ts
│  ├─ orders/                 # feature area
│  │  ├─ order-list/
│  │  │  ├─ order-list.ts
│  │  │  ├─ order-list.html
│  │  │  ├─ order-list.css
│  │  │  └─ order-list.spec.ts
│  │  ├─ order-detail/
│  │  ├─ orders.routes.ts
│  │  └─ order-api.ts          # service
│  └─ shared/                  # only things shared by several features
```

## 2. Layering and responsibilities

- **Components are presentation.** Code in a component should relate to the UI. Move UI-independent logic (validation rules, data transformations) to separate functions or classes in their own files.
- **Services own data access, business logic and logging.** Single responsibility each. Components do not call `HttpClient` directly; wrap it in an injectable service.
- Keep templates simple. When an expression gets complex, move it to a `computed()`.
- **Single source of truth.** Do not duplicate shared state across components.
- Never write state into a parent, child or ancestor component from a query. It makes brittle code and causes `ExpressionChangedAfterItHasBeenChecked` (NG0100).
- Avoid direct DOM access. Express structure in templates and update it with bindings. Legitimate uses: focus, measuring geometry, reading text, native observers (Mutation, Resize, Intersection). If you must touch the DOM, use `inject(ElementRef).nativeElement`. `Renderer2` does not work in SSR.
- Never set `innerHTML` directly. Use template bindings, which sanitize.
- Component inheritance is allowed but rarely needed. If the base class has constructor dependencies, the child must pass them to `super(...)`, and must call `super.ngOnInit()` if it overrides `ngOnInit`.

## 3. Dependency injection

- Services: `@Injectable({ providedIn: 'root' })` for singletons. This is tree-shakable and preferred over listing the service in `ApplicationConfig.providers`.
- Use `inject()` instead of constructor parameters (style guide). Call it only in an injection context: field initializers, the constructor, a provider `useFactory`, an `InjectionToken` factory. Route guards, resolvers and `loadComponent`/`loadChildren` loaders also run in an injection context.
- `inject()` outside a context throws NG0203. If you need it later, store the result in a field, or use `runInInjectionContext(injector, fn)`. In your own `inject*` helpers, call `assertInInjectionContext`.
- Non-class values (config, functions, `Storage`) use `new InjectionToken<T>('description')`. TypeScript interfaces cannot be tokens. A token with a `factory` is root-provided and tree-shakable.
- Provider forms: `useClass` (new instance), `useExisting` (alias, same instance), `useValue`, `useFactory` (with `deps`), `multi: true` (injects an array).
- **Scope providers deliberately:**
  - Global singletons and config (`provideRouter`, `provideHttpClient`): `app.config.ts`.
  - Feature-only services: route `providers`.
  - One instance per component instance: component `providers`. It is destroyed with the component and overrides a root service in that subtree.
  - `viewProviders` are not visible to projected content, `providers` are.
- Injection modifiers go in the `inject()` options: `{ optional, self, skipSelf, host }`. Do not combine `host` + `self` or `skipSelf` + `self`.
- Break circular references with `forwardRef(() => Class)`.
- Libraries: expose `provideX(config)` functions returning providers, not bare tokens.

## 4. State and reactivity (signals)

- Local and derived state uses signals. Read by calling (`count()`); write with `set()` / `update()`. `computed()` is read-only, lazy and memoized.
- `linkedSignal` is writable state that resets when its source changes. To keep state across changes (for example, the selected option), use `{ source, computation: (newSource, previous) => ... }` and give the generics explicitly: `linkedSignal<Source, Result>`.
- Default equality is `Object.is`. Pass `{ equal }` for custom equality.
- **`effect()` is for side effects only:** logging, analytics, syncing to `localStorage`, custom DOM, canvas or third-party UI. The docs call it "rarely needed". Never use it to propagate state: it causes `ExpressionChangedAfterItHasBeenChecked`, circular updates and extra change-detection cycles. Use `computed()`.
- `effect()` must be created in an injection context (field initializer or constructor), or pass `{ injector }`. Use `onCleanup` for long-running work and `untracked()` to read a signal without tracking it.
- RxJS interop: `toSignal(obs$, { initialValue })` for template state; `takeUntilDestroyed()` for manual subscriptions (in an injection context, or pass `DestroyRef`).
- Do not use `mutate` on signals. Replace values immutably.
- `resource()` / `httpResource()` are experimental (see section 0).

## 5. Components, templates and class layout

**Class layout**
- Group Angular members first, then other properties, then methods: injected dependencies, `input`/`model`, `output`, queries, other properties, methods.
- Members used only by the template are `protected`. Public members form the component's API.
- Members initialized by Angular (`input`, `model`, `output`, `viewChild`...) are `readonly`.
- Name event handlers for what they do (`saveUserData()`), not for the event (`handleClick()`). Use key modifiers: `(keydown.control.enter)="commitNotes()"`.
- Lifecycle hooks stay short: call well-named methods. Implement the hook interface (`OnInit`, `OnDestroy`...). Avoid `ngDoCheck`, `ngAfterContentChecked`, `ngAfterViewChecked`.
- Do not change state inside `ngAfterContentInit`, `ngAfterViewInit` or the `*Checked` hooks (NG0100). Reading query results there is fine.
- DOM work goes in `afterNextRender` / `afterEveryRender` (injection context, never run on the server). Put writes in the `write` phase and reads in the `read` phase. Avoid the default `mixedReadWrite`.
- Cleanup: `DestroyRef.onDestroy(cb)`; guard async work with `destroyRef.destroyed`.

**Selectors, inputs, outputs**
- Component selectors: hyphenated element name with the project prefix (CLI default `app-`). Never the `ng` prefix. Directive selectors use the same prefix; attribute selectors are camelCase (`[appTooltip]`).
- Extending a native element: attribute selector (`button[app-upload]`). Angular does not warn if a consumer forgets to import it; it just does not apply.
- `input()` / `input.required()`, `model()` for two-way binding (creates `<name>Change`), `output()`. Declare them only as field initializers.
- Inputs: no alias, no selector-style prefix, avoid names that collide with DOM properties. Outputs: camelCase, no `on` prefix, avoid native event names, no alias. Custom events do not bubble.
- `transform` functions must be pure and static. Use `booleanAttribute` / `numberAttribute`.
- Prefer `[class.x]` / `[style.x]` over `ngClass` / `ngStyle`. Use `host: {}` instead of `@HostBinding` / `@HostListener`.

**Templates**
- Native control flow only. `@for` always has `track` (unique id; `$index` only for static lists). Add `@empty`. `@switch` has no fallthrough.
- `@let x = expr;` for local template variables (one per statement, read-only, scoped to the view).
- Expressions cannot use: arrow functions, `new`, `instanceof`, destructuring, declarations, bitwise operators, or globals such as `Number` / `parseInt`. Put that logic in the class.
- Use `{{ signal() }}` for values that change over time.
- Pipes are pure by default. Name them in camelCase (no hyphens) and implement `PipeTransform`. Use parentheses when mixing pipes with ternaries. Avoid `pure: false`.
- Do not wrap `<ng-content>` in `@if` / `@for`; the content is created anyway. Use `<ng-template>` for conditional content.
- `<ng-container>` ignores attribute bindings and listeners. `<ng-template>` renders nothing until you render it with `NgTemplateOutlet`.
- `@defer`: do not defer above-the-fold content (it causes layout shift). Give nested defer blocks different triggers. Wrap the block in `aria-live="polite"`. `@placeholder` is the only part rendered on the server unless you use incremental hydration.
- Styles: keep the default `Emulated` encapsulation. Avoid `::ng-deep`. `<style>` cannot contain bindings.

**Queries**
- `viewChild`, `viewChildren`, `contentChild`, `contentChildren` return signals. Use `.required` when the result is guaranteed. Queries never cross component boundaries. Locators: a class, a template variable name or a provider token. CSS selectors are not supported.

## 6. Routing

- Register routes with `provideRouter(routes)`. Matching is first-match-wins: order from specific to generic and put `**` (404) last. Use `pathMatch: 'full'` for `''` redirects.
- Lazy load with `loadComponent` / `loadChildren`. Keep primary landing routes eager. Avoid deep nested lazy loading.
- **Always define a `title`** (accessibility). Use a string or a `ResolveFn`; for a central format, provide a custom `TitleStrategy`.
- Read route data with `withComponentInputBinding()` and `input()`. It binds path params, query params, static data and resolved data. Missing values arrive as `undefined`, so include `undefined` in the type. Use `paramsInheritanceStrategy: 'always'` to bind parent params.
- `ActivatedRoute` observables for changing params; `snapshot` is static, so do not read it once if the component can be reused with new params.
- Guards are functions (`CanActivateFn`, `CanActivateChildFn`, `CanDeactivateFn`, `CanMatchFn`) and may call `inject()`. To redirect, return a `UrlTree` or `RedirectCommand`; do not return `false` and then call `navigate`. `CanMatch` returning `false` tries other routes.
- **Never rely on client-side guards as the only access control.** Enforce authorization on the server.
- Resolvers (`ResolveFn`) block navigation: keep them light, add timeouts and handle errors (`catchError` returning a `RedirectCommand`, or `withNavigationErrorHandler`). An unhandled resolver error fails the navigation.
- Navigate with `routerLink` (import `RouterLink`) or `Router.navigate([...])`. Use `queryParamsHandling: 'merge'` to keep other query params. Parent routes with `children` need their own `<router-outlet />`.
- Mark the active link with `routerLinkActive` (it also sets `aria-current` via `ariaCurrentWhenActive`).
- Customize strategies (`RouteReuseStrategy`, `PreloadingStrategy`, `UrlMatcher`) only when the default does not fit.

## 7. Data access (HTTP)

- Provide with `provideHttpClient(...)` in `app.config.ts`. Options: `withInterceptors`, `withFetch()` (no upload progress), `withXsrfConfiguration`. Prefer it over `HttpClientModule`.
- Put `HttpClient` calls in services. `get<T>()` only asserts the type; nothing validates the response. Use `unknown` or validate when the data is uncertain.
- Request observables are cold: nothing is sent until subscribed (`async` pipe, `toSignal`, `firstValueFrom` or `subscribe`). Each subscription sends a new request. Unsubscribing aborts it.
- Handle errors with `catchError`. Errors arrive as `HttpErrorResponse`; network and timeout errors have `status` 0. Use `retry()` only for transient errors.
- `HttpParams` and `HttpHeaders` are immutable: `set` / `append` return new objects.
- Interceptors: functional (`HttpInterceptorFn`) via `withInterceptors([...])`, executed in array order. Use `req.clone()`. Bodies are not deeply immutable, so keep interceptors idempotent (retries rerun them). `next()` emits all events; check `HttpEventType.Response`. Use `HttpContext` for interceptor-only flags.
- Use `httpResource` only for reads and only with approval (experimental). Never for mutations.

## 8. Forms

- Reactive forms for anything non-trivial. Template-driven only for simple forms.
- Typed reactive forms: `inject(NonNullableFormBuilder)` or `{ nonNullable: true }` so `reset()` restores the initial value. `new FormControl(null)` is typed `FormControl<null>`: write `new FormControl<string | null>(null)`.
- `FormGroup.value` is partial (disabled controls are omitted). Use `getRawValue()` for the full typed value. Optional controls need an explicit interface with `?` fields. Use `FormRecord` for dynamic homogeneous keys. `Untyped*` only for migration or heterogeneous groups.
- `setValue()` is strict; `patchValue()` fails silently on structure errors. Prefer `setValue` when structure matters.
- Validation: sync validators in the 2nd constructor argument, async in the 3rd. Async validators must complete (use `first` / `take`), handle HTTP errors, and can use `updateOn: 'blur'` to reduce requests. Cross-field validators go on the parent `FormGroup`.
- Show errors only when the control is `invalid` and (`dirty` or `touched`). Keep the `required` attribute in the template for accessibility.
- Template-driven: `[(ngModel)]` inside a form needs a `name`. Custom validator directives register with `useExisting`, not `useClass`.
- A child control's `ValueChangeEvent` fires before the parent's `value` updates; subscribe to the parent's `events` instead.

## 9. Error handling

- **Handle errors at the call site** (`try...catch`, `catchError`) so the caller can recover or show a message. Do not rely on `ErrorHandler` for expected errors. Errors need context, not generic messages.
- Angular reports to `ErrorHandler` only errors thrown in framework-invoked code (constructors, lifecycle hooks) and async errors from contracts such as `AsyncPipe`.
- `ErrorHandler` is the channel for unexpected errors: logging and error tracking. Provide a custom one in `ApplicationConfig`.
- Client apps include `provideBrowserGlobalErrorListeners()` (CLI default). It forwards `error` and `unhandledrejection` to `ErrorHandler`. Do not remove it unless you add your own listeners.
- A `resource` exposes errors through `status` / `error`, not through `ErrorHandler`. Check `hasValue()` before `value()`.
- Do not disable TestBed's `rethrowApplicationErrors`, except in rare tests.

## 10. Security

- Interpolation and bindings are sanitized by Angular. Never build templates by concatenating user input, and do not compile templates at runtime with user data. Use AOT (the CLI default).
- Do not bind untrusted data to `innerHTML` without review. Avoid `bypassSecurityTrustHtml|Script|Style|Url|ResourceUrl`: audit-required, use only on values you inspected, and wrap in a reviewed method. Resource URLs (`<iframe src>`, `<script src>`) cannot be sanitized.
- Configure a `Content-Security-Policy` with per-request nonces (`autoCsp`, `ngCspNonce` or `CSP_NONCE`). Trusted Types is strongly encouraged.
- XSRF: `HttpClient` reads the `XSRF-TOKEN` cookie and sends `X-XSRF-TOKEN` on mutating requests to relative URLs only. The backend must set the cookie and verify the header. Use `withXsrfConfiguration` for custom names.
- Never store secrets in the client bundle. Keep Angular and its dependencies updated (`ng update`).

## 11. Accessibility

- All UI must pass AXE checks and WCAG AA (focus management, contrast, ARIA). Use the Angular ESLint accessibility rules.
- ARIA bindings use the `attr.` prefix: `[attr.aria-label]="label()"`.
- Reuse native elements (`<button>`, `<a>`). Build components on the native element with an attribute selector instead of re-creating its behavior.
- After route navigation, move focus explicitly (do not let it fall to `<body>`) and set a page title.
- Use CDK a11y tools: `LiveAnnouncer`, `cdkTrapFocus` for modals.
- Wrap `@defer` blocks in an `aria-live` region.

## 12. Performance

- `ChangeDetectionStrategy.OnPush` on all components. With OnPush, never mutate an object passed as input while keeping the same reference.
- No slow computations in template expressions or in `ngDoCheck`, `ngAfterContentChecked`, `ngAfterViewChecked`, `ngOnChanges`. Improve the algorithm first, then use a pure pipe or memoization.
- Zone-based apps: run non-UI recurring work and third-party setup in `NgZone.runOutsideAngular()`. Re-enter with `NgZone.run()` to update the view.
- Zoneless (>= 20.2, team decision): change detection runs only on `markForCheck`, `AsyncPipe`, `ComponentRef.setInput`, signal updates read in templates, and listener callbacks. Do not rely on `NgZone.onStable` / `onMicrotaskEmpty` (they never emit); use `afterNextRender` / `afterEveryRender`.
- `NgOptimizedImage`: use `ngSrc` (never also `src`); `width` and `height` are required (except `fill`); `priority` only on the LCP image; `fill` needs a positioned parent; `placeholder` needs a loader or a data URL under 4 KB.
- Lazy load routes and heavy UI (`@defer`). Profile with Angular DevTools before optimizing.

## 13. SSR and hydration (only if the project uses SSR)

- Never touch `window`, `document`, `navigator` or `location` directly. Inject `DOCUMENT` and put browser-only code in `afterNextRender`.
- Server and client DOM must match: valid HTML (`<tbody>` in tables, no `<div>` in `<p>`, no nested `<a>`), no manual DOM changes. `ngSkipHydration` is a last resort, valid on component host nodes only. Avoid it on the root component: it disables hydration for the whole app.
- Per-request values use `useFactory`; `useValue` providers persist across requests. `REQUEST` and `RESPONSE_INIT` are `null` in the browser.
- Do not cache sensitive or user-specific data in the HTTP transfer cache.
- Wait for async work before serialization with `PendingTasks`.

## 14. Testing

- Spec files end in `.spec.ts` and sit next to the source. Keep the runner the project already uses (Karma + Jasmine by default).
- Test services and pipes in isolation without `TestBed` when possible. Use spies. Mock sparingly: over-mocking makes tests brittle and diverge from production. Never call real servers.
- `TestBed`: configure inside `beforeEach`, never after `createComponent()`. `createComponent` does not run change detection: call `fixture.detectChanges()` (or `await fixture.whenStable()`).
- Set input values via `dispatchEvent(new Event('input'))`. Use stub components with `overrideComponent` (`set` replaces all imports). Do not overuse `NO_ERRORS_SCHEMA`. Component-level `providers` must be replaced with `overrideComponent`.
- HTTP tests: `provideHttpClient()` **before** `provideHttpClientTesting()`. Flow: trigger, `expectOne`, assert, `flush`, `verify()` in `afterEach`. Test error paths with `flush(msg, { status })` and `req.error(...)`.
- Async: `fakeAsync` + `tick()` / `flush()`, or `await fixture.whenStable()`. `fakeAsync` does not work with XHR and fails if timers remain pending.
- Routing: use `RouterTestingHarness` with real `provideRouter`. Do not mock the Router.
- Subscribe in tests with both `next` and `error` callbacks.
- Use component harnesses (`@angular/cdk/testing`) for shared widgets. Harness calls are async: always `await`.

## 15. Definition of done

Before finishing any change, confirm:
1. The structure and naming match section 1 and the project's existing conventions.
2. Components are presentation-only, with logic in services or pure functions; class layout follows section 5.
3. Providers are scoped on purpose; every `inject()` is in an injection context.
4. State uses signals; no `effect()` for state propagation; every subscription has cleanup.
5. Routes are lazy where appropriate, have titles, and guards are not the only access control.
6. Errors are handled at the call site and shown to the user.
7. No unsafe `bypassSecurityTrust*` or `innerHTML`; accessibility checks hold.
8. OnPush, `track`, `NgOptimizedImage` and `@defer` used where they apply.
9. Tests cover the change, including error paths.
10. Build, lint and tests were actually run, and the real results are reported.

## 16. Not covered by the docs (do not invent)

The Angular 20 docs read for this file do not state:
- whether writing a signal inside an `effect` needs any option, nor rules for `toSignal` / `toObservable` beyond the examples. Check https://v20.angular.dev before relying on them.
- how to opt absolute-URL API calls into XSRF protection.
- how zoneless apps should use `fakeAsync` (it depends on `zone.js/testing`).
- whether `ngOnChanges` fires for signal inputs. Do not assume it does; use `computed` / `effect`.

If a rule here conflicts with the codebase or with a newer reading of the docs, say so instead of silently choosing.
