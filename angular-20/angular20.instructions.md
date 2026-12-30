---
description: 'Angular 20 coding conventions: standalone, signals, native control flow, OnPush. Version-pinned: avoids APIs that only exist in Angular 21/22.'
applyTo: '**/*.ts,**/*.html,**/*.css,**/*.scss'
---

# Angular 20 instructions

Base: official Angular v20 guidelines (https://v20.angular.dev/assets/context/guidelines.md), plus the corrections below.
This project is on **Angular 20**. Do not suggest APIs or defaults from Angular 21/22. If unsure whether an API exists in 20, check https://v20.angular.dev before using it.

## Version guardrails (what differs from newer docs)

- **Always set `changeDetection: ChangeDetectionStrategy.OnPush`** on every component. OnPush is only the default in v22+.
- **Do NOT use Signal Forms** (`@angular/forms/signals`). That package does not exist in Angular 20.x (it appears in 21). Use Reactive Forms (`FormBuilder` / typed `FormGroup`).
- **Do NOT use the `@Service` decorator.** Use `@Injectable({ providedIn: 'root' })`.
- **Zoneless**: developer preview in 20.0, stable in **20.2** (20.1 not checked). Only use `provideZonelessChangeDetection()` if the installed version is >= 20.2 and the team decided to go zoneless. Otherwise keep zone.js.
- **`resource()`, `rxResource()` and `httpResource()` are experimental in 20.x** (official v20 docs carry the "experimental" banner). Do not introduce them in production code without team approval. Prefer `HttpClient` + RxJS, converted with `toSignal()` when needed.
- Stable since 20.0 and OK to use: `signal`, `computed`, `effect`, `linkedSignal`, `toSignal`, `input`, `output`, `model`, signal queries, `@defer`, `withIncrementalHydration()`.
- `NgIf`, `NgFor` and `NgSwitch` are deprecated since 20.0 (marked "intent to remove in v22"). Use native control flow.
- Do not assume Vitest as the default test runner (that is newer). Follow the runner already configured in the project.
- Do not assume globals like `new Date()` are testable. Inject a clock/service when the value matters for tests.

## TypeScript

- Strict typing. Prefer inference when the type is obvious.
- Avoid `any`; use `unknown` when the type is uncertain.

## Components

- Standalone only. Never use `NgModule` for new code.
- Do NOT write `standalone: true` (it is the default).
- Small, single-responsibility components.
- `input()` / `input.required()`, `output()`, `model()` instead of `@Input` / `@Output`.
- `computed()` for derived state; `linkedSignal()` for state that resets when a source changes.
- Do NOT use `@HostBinding` / `@HostListener`; use the `host` object in the decorator.
- Do NOT use `ngClass` / `ngStyle`; use `[class.x]` / `[style.x]` bindings.
- Inline template only for small components; otherwise separate `.html` / `.css` and paths relative to the TS file.
- Use `NgOptimizedImage` (`ngSrc`) for static images (not for inline base64).
- Do NOT import `CommonModule`; import only what the template uses (`AsyncPipe`, `DatePipe`, ...).

## Templates

- Native control flow only: `@if`, `@for` (always with `track`), `@switch`. Never `*ngIf`, `*ngFor`, `*ngSwitch`.
- `@defer` for heavy below-the-fold content.
- No complex logic in templates; move it to `computed()`.
- Use the `async` pipe for observables in templates.

## State and services

- Signals for local state. Pure, predictable transformations.
- Never use `.mutate()` on signals; use `set()` / `update()`.
- Single-responsibility services, `providedIn: 'root'` for singletons.
- Use `inject()` instead of constructor injection.
- RxJS: unsubscribe with `takeUntilDestroyed()` or the `async` pipe; no nested subscriptions.

## Routing

- Lazy load feature routes with `loadComponent` / `loadChildren` pointing to route arrays. No lazy `NgModule`s.
- Functional guards, resolvers and interceptors (`CanActivateFn`, `HttpInterceptorFn`).

## Accessibility and security

- Must pass AXE checks and WCAG AA (focus management, contrast, ARIA).
- Use `<button>` for clicks, never `(click)` on a bare `<div>`.
- Never call `bypassSecurityTrust*` with user input; no secrets in `environment.ts`.
