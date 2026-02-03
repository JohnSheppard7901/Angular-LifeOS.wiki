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

**Routing with a Layout Component**

In real-world applications, routes are often grouped under a layout component.
```ts
export const routes = [
  {
    path: '',
    component: LayoutComponent,
    children: [
      { path: 'dashboard', component: DashboardComponent },
      { path: 'tasks', component: TasksComponent }
    ]
  }
];
```


```html
<nav>Navigation</nav>

<router-outlet></router-outlet>
```
In this setup:
- the layout component (Navbar) stays visible
- only the content inside router-outlet changes


## Navigating Between Routes

Navigation can be triggered using routerLink.

```html
<a routerLink="/dashboard">Dashboard</a>
<a routerLink="/tasks">Tasks</a>
```
