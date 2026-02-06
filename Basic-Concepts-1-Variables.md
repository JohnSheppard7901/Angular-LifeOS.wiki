# Data Binding

Angular's data binding is the mechanism that connects your TypeScript code (component) with your HTML template, ensuring that your UI and your application data stay in sync automatically.

There are four types of data binding in Angular:
- Interpolation
- Property Binding
- Event Binding
- Two-Way Binding

## 1. Interpolation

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



## 2. Property Binding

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
Purpose: Respond to user actions in the template and trigger component methods.
- One-way binding: from template → component
- Common events: `click`, `input`, `submit`, `mouseenter`, etc.


```ts
// TypeScript
export class AppComponent {
  name: string = "John";

  changeName() {
    if(this.name === "John"){
      this.name = "Rodney";
    }else{
      this.name = "John";
    } 
  }
}
```

```html
<!-- HTML -->
<p>
   Hello {{name}}
</p>
<button (click)="changeName()">Change name toggle</button>

```
When the user clicks the Change name toggle button, Angular calls `changeName()` and automatically updates the paragraph text to reflect the new name value.

## 4. Two-Way Binding
Purpose: Keep a component property and a form input in sync automatically.
- Two-way binding: changes in the component update the UI, and changes in the UI update the component.
- Uses `[(ngModel)]` directive (requires `FormsModule`).


```ts
// TypeScript
export class AppComponent {
  name: string = "";
}
```

```html
<!-- HTML -->
<p>
   <input type="text" [(ngModel)]="name">
</p>

```

- The user types in the input → name updates automatically.
- Component changes name → input field updates automatically.

Perfect for forms, search bars, or any input where the UI and data must stay consistent.

---

# Signal

- A **signal** is a smart variable that notifies the UI when it changes.
- It allows **reactive updates** without explicitly using Observables or manual change detection.


```ts
// TypeScript
import { signal } from '@angular/core';

export class CounterComponent {
  // Create a signal with initial value 0
  counter = signal(0);

  increment() {
    this.counter.set(this.counter() + 1); // update the signal
  }
}
```

```html
<!-- HTML -->
<p>Count: {{ counter() }}</p>
<button (click)="increment()">Increment</button> <!-- <-uses event binding -->
```

- counter is a signal holding a number.
- counter() in html reads the value.
- counter.set() updates the value.
- The template automatically updates whenever the signal changes.


The signal is only changed by the component, which means: only in the TypeScript code (the *.ts file of the component).

The HTML/template can read the value, e.g., {{ counter() }}. But the template (html code) cannot directly change the value. There is no automatic two-way binding like with [(ngModel)].


Other signal examples:

```ts
// TypeScript

//String
  firstName: Signal<string> = signal("John"); //with typecast
  lastName = signal("Sheppard");              //without typecast

  //int
  roomNr = signal(409);

  //boolean
  done = signal(false);

  //Array
  cityList: Signal<Array<string>> = 
    signal(["Atlantis", "Mexiko City", "Honkong"]);

  //Object
  person = signal({
    name: "Frey",
    age: 25
  });
```

```html
<!-- HTML -->

 <p> {{ ( done() ) }} </p>
 <p> {{ (cityList() ) }} </p>
 <p> {{ (person().name) }}</p>

```


```ts

```