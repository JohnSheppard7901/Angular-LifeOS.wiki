# Rendering a Component

## 1. Rendering a Specific Component Directly

A component can be rendered explicitly by using its selector inside another component’s template.
First add the components name in other components imports, then add selector name in html as a tag: 
`<app-task-list></app-task-list>`. Angular creates and inserts the TaskListComponent wherever its selector appears.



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