# Rendering a Component

## 1. Rendering a Specific Component Directly

A component can be rendered explicitly by using its selector inside another component’s template.
First add the **component’s** name to the **imports** of another component, then add the selector name in the HTML as a tag:
`<app-task-list></app-task-list>`. Angular creates and inserts the **TaskListComponent instance** wherever its selector appears.


## 2. Rendering Components via Layout and Router

In professional Angular applications, a **layout component** is used to define shared UI elements (e.g. navigation, sidebar, footer), while the main content changes depending on the route.

Angular renders different components inside a layout using the `router-outlet`.

**Example**
```html
<nav>
  <a routerLink="/dashboard">Dashboard</a>
  <a routerLink="/tasks">Tasks</a>
</nav>

<main>
  <router-outlet></router-outlet>
</main>
```

The router-outlet acts as a placeholder where Angular injects the component matching the current route.



## 3. Conditional Component Rendering

Components can be rendered conditionally based on application state.

Example
```html
@if (showTasks) {
  <app-task-list />
}
```
This allows components to appear or disappear dynamically without routing.


---


# Routing

Routing in Angular is used to control which component is shown for a specific URL.
It allows an application to behave like a multi-page app while actually being a Single Page Application (SPA).


All routes are defined in the `app.routes.ts` file.

In this file you decide:
- which routes exist
- how they are named (URL paths)
- which components they render


```ts
import { Routes } from '@angular/router';
import { DashboardComponent } from './pages/dashboard.component';
import { TasksComponent } from './pages/tasks.component';

export const routes: Routes = [
  { path: 'dashboard', component: DashboardComponent },
  { path: 'tasks', component: TasksComponent }
];
```

Meaning: `/dashboard` renders `DashboardComponent`, `/tasks` renders `TasksComponent`.
If a route is not defined here, it does not exist in the application.

--- 

## Routing with a Layout Component

In real-world applications, routes are often grouped under a layout component. This pattern is used when multiple pages should share the same UI structure, such as a navigation bar, sidebar, or header.
```ts
export const routes: Routes = [ 
    {
        path: '',
        component: Layout,
        children: [
            { path: '', redirectTo:'dashboard', pathMatch: 'full' },
            { path: 'dashboard', component: Dashboard },
            { path: 'todos', component: Todopage }
        ]
  }
];
```


```html
<!-- HTML -->
<nav>Navigation</nav>

<router-outlet></router-outlet>
```
In the shown example, the root path (`''`) uses a Layout component and defines its pages as child routes. This means the layout is loaded once and remains visible while only the page content changes.

The `children` array contains all routes that should appear inside the layout. When navigating to `/dashboard` or `/todos`, Angular renders the corresponding component inside the layout instead of replacing the entire view. This allows elements such as navigation bars to stay on screen while switching between pages.

The default child route with an empty path redirects to `dashboard`. This route is triggered when the application is opened at `/`. Angular first matches the parent route, renders the layout component, and then evaluates its child routes. Since the child path is empty, the redirect is applied and the user is automatically navigated to `/dashboard`. Without this redirect, the layout would be visible but no page content would be displayed.

For child routes to render correctly, the layout template must contain a `<router-outlet>`. This outlet defines where the active child route is displayed. In this setup, the navigation remains visible while the routed page component is rendered inside the outlet.

When using standalone components, the `RouterOutlet` must also be explicitly imported in the layout component. If it is not imported, Angular cannot render the child routes and only the static layout content will appear. This grouped routing pattern creates a clean separation between layout and page content and is the foundation for scalable routing in professional Angular applications.


## Wildcard Route
If a user manually enters a route in the browser URL that does not exist, the application will not know what to display and could break. To prevent this, a Wildcard Route (404 route) should be defined. The wildcard route matches any path that does not exist in the routes configuration.

```ts
export const routes = [
  {
    path: '**',
    redirectTo: 'dashboard'
  }
];
```
Alternatively, instead of redirecting, you can create a dedicated NotFound page and redirect to that page. This gives the user feedback that the route does not exist.



## Navigating Between Routes

Navigation between routes in Angular can be triggered using `routerLink`. To use it in a template, make sure that `RouterLink` is imported in the component's `imports` array if you are using standalone components.


```html
<a routerLink="/dashboard">Dashboard</a>
<a routerLink="/tasks">Tasks</a>
```

The value inside `routerLink` corresponds to the paths defined in the `app.routes.ts` file. Unlike a regular HTML `href`, `routerLink` does not trigger a full page reload, so the navigation is handled by Angular and the application stays fast and responsive.


Alternatively you can also navigate in TypeScript using the Router service:

```ts
constructor(private router: Router) {}

goToDashboard() {
  this.router.navigate(['/dashboard']);
}
```
