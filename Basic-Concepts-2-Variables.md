# Data Binding

Angular's data binding is the mechanism that connects your TypeScript code (component) with your HTML template, ensuring that your UI and your application data stay in sync automatically.

There are four types of data binding in Angular:
- Interpolation
- Property Binding
- Event Binding
- Two-Way Binding

## 1. Interpolation:

Purpose: Display data from the component in the HTML.
- One-way binding: from component → template
- The template shows the value, but changing the template does not affect the component variable.


Nur einseitig: HTML bekommt den Wert aus der ts file, Code wird nicht beeinflusst.
```ts
// TypeScript
export class AppComponent {
  name: string = "John";
}
```

```html
<!-- HTML -->
<p>Hello {{ name }}</p>
```
What happens:
Angular replaces {{ name }} with "John" when rendering the template.
If name changes in the component, Angular automatically updates the displayed value.



## 2. Property Binding:

Purpose: Bind a component property to an HTML element property (like `src`, `value`, `disabled`, etc.)
- One-way binding: from component → template
- Useful when you want to dynamically set element attributes or properties.

**Example 1 – Image source:**
```ts
// TypeScript
export class AppComponent {
  imageUrl: string = 'logo.png';
}
```

```html
<!-- HTML -->
<img [src]="imageUrl">
```

Angular sets the src attribute automatically.
Changing imageUrl in the component updates the displayed image in the template.


**Example 2 – Dynamic CSS class:**
```css
/* CSS */
.color1 { color: red; }
.color2 { color: blue; }
```

```ts
// TypeScript
export class AppComponent {
  color: string = "color2";
}
```

```html
<!-- HTML -->
<p [class]="color">
   This is my dashboard. Yay. 
</p>
```

Angular sets the element's class to color2.
Changing color in the component updates the element's style automatically.


## 3. Event Binding
für funktionen