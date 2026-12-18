# Dashboard Starter

Angular 22 application with Angular Material.

## Adding a page

Each page lives in its own folder under `src/app/features/` and is lazy-loaded, so its code only downloads when someone opens it. Example for a "Reports" page:

1. **Create the component:**

   ```bash
   ng g c reports --path src/app/features
   ```

   This creates `src/app/features/reports/` with `reports.ts`, `.html`, `.scss` and `.spec.ts`.

2. **Add a route** in `src/app/app.routes.ts`:

   ```ts
   export const routes: Routes = [
     {
       path: 'reports',
       title: 'Reports', // browser tab title
       loadComponent: () => import('./features/reports/reports').then((m) => m.Reports),
     },
   ];
   ```

   `loadComponent` with `import()` makes the page **lazy-loaded**: the build puts it in its own file, which the browser downloads only when the page is first opened. This keeps the initial download small as pages are added. Don't import the component at the top of the file and use `component: Reports` instead, as that bundles it into the initial download.

3. **Add it to the sidenav** in the `navItems` array in `src/app/core/layout/sidenav/sidenav.ts`:

   ```ts
   { label: 'Reports', icon: 'bar_chart', route: '/reports' },
   ```

   `icon` is a Material Symbols name. Browse them at [fonts.google.com/icons](https://fonts.google.com/icons) and use the name shown there in lowercase, e.g. `bar_chart`.

`route` must match the route's `path` with a leading `/`. The link is highlighted when that page is open.


- **Home has no page yet.** Its nav link goes to `/`, but no route has `path: ''`, so the content area is empty. Add one with the steps above.
- **Links only highlight on an exact URL match.** A page with sub-pages, e.g. `/reports/123`, won't keep "Reports" highlighted. To change that, edit `[routerLinkActiveOptions]` in `sidenav.html`.

## Possible Extensions

1. A loading/spinner interceptor that tracks in-flight requests globally.
2. A user-facing notification service so errors surface consistently rather than through ad hoc alert() calls.
3. Error handling
   - httpErrorInterceptor handles failed API calls. It turns them into an ApiError, shows one clear notification (including the reference id for server errors), and re-throws so the calling code can still react.
   - GlobalErrorHandler handles everything else: template errors, bugs in effects, unhandled promises. It logs the error and shows a generic message, and skips errors layer 1 already reported, so you never get two messages for one failure.

## Code quality: ESLint, Prettier, Husky and lint-staged

Husky is installed automatically by `npm install` (via the `prepare` script).

If any `.ts` or `.html` file is staged, these run in order and the first failure stops the commit:

1. **Prettier** formats the staged `.ts` / `.html` files. The formatted version is committed.
2. **ESLint** checks the staged `.ts` files (including `*.spec.ts`).
3. **Type check (app)**: `ngc -p tsconfig.app.json --noEmit` checks the whole app, including component templates.
4. **Type check (tests)**: `tsc -p tsconfig.spec.json --noEmit` checks the spec files.

If only `.scss`, `.css`, `.json` or `.md` files are staged, only Prettier runs. Other file types are not checked.

Only the JavaScript and TypeScript recommended rule sets are used, plus `no-unreachable`.
