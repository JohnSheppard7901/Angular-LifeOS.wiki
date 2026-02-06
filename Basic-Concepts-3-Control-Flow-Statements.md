Angular Control Flow is used in **templates (html)** to control **when**, **how**, and **how often** elements are rendered in the DOM.  
It is comparable to `if`, `for`, and `switch` statements in regular programming languages, but designed for HTML templates.

Control Flow allows you to:
- Show or hide UI elements conditionally
- Render lists of data
- Handle loading, empty, and error states
- Keep templates clean and readable



## `@if` – Conditional Rendering

```html
@if (isLoggedIn) {
  <p>Welcome back!</p>
} @else {
  <p>Please log in.</p>
}
```

if with a signal:
```html
@if (loading()) {
  <p>Loading...</p>
}
```

## `@switch` - Multiple Conditions
```html
@switch (status) {
  @case ('loading') {
    <p>Loading...</p>
  }
  @case ('success') {
    <p>Success!</p>
  }
  @default {
    <p>Unknown state</p>
  }
}
```


## `@for` - Rendering Lists
```html
@for (task of tasks; track task.id) {
  <li>{{ task.title }}</li>
} @empty {
  <li>No tasks available</li>
}
```
- @empty handles empty arrays

