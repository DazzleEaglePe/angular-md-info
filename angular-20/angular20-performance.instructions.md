---
description: 'Angular 20 performance rules (Core Web Vitals focused). Adapted from awesome-copilot performance-optimization, Angular section NG1-NG6, corrected for Angular 20.'
applyTo: '**/*.ts,**/*.html'
---

# Angular 20 performance rules

Severity: IMPORTANT / SUGGESTION. CWV = Core Web Vitals metric affected.

## NG1: Change detection (IMPORTANT, INP)
- Every component sets `ChangeDetectionStrategy.OnPush` (not the default in v20).
- Drive UI from signals / `computed()`; avoid mutating objects in place.
- Zoneless (`provideZonelessChangeDetection()`): preview in 20.0, stable from 20.2. Adopt only if >= 20.2 and agreed by the team. Keep OnPush either way.

## NG2: Images (IMPORTANT, LCP + CLS)
- `<img ngSrc="/hero.jpg" alt="..." width="1200" height="600" priority />` for static images; `priority` only for the LCP image.

## NG3: Defer below-the-fold work (SUGGESTION, INP)
```html
@defer (on viewport) {
  <app-heavy-chart [data]="chartData()" />
} @placeholder {
  <div class="chart-skeleton"></div>
}
```
- Use for modals, drawers, charts and heavy widgets not needed on first paint.

## NG4: Lists (IMPORTANT, INP)
- `@for (item of items(); track item.id)`. Never track by index for reorderable data.
- Use Angular CDK Virtual Scroll for large lists.

## NG5: Subscriptions and effects (IMPORTANT)
- RxJS: `takeUntilDestroyed()` or `async` pipe.
- `effect()` is stable in 20 but is for side effects only (logging, DOM, storage). Do not use it to propagate state between signals; use `computed()` / `linkedSignal()`.

## NG6: SSR (IMPORTANT, LCP/INP)
- If the app uses SSR, enable incremental hydration (stable in 20):
```ts
provideClientHydration(withIncrementalHydration())
```
- Combine with `@defer (hydrate on viewport)` for below-the-fold content.

## NG7: Bundle (SUGGESTION)
- Lazy load feature routes with `loadComponent` / `loadChildren`.
- Import only the directives/pipes a standalone component needs; no `CommonModule`.
