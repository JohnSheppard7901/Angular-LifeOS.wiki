# Data Binding

es gibt 4 arten von data binding

## 1. Interpolation:

Nur einseitig: HTML bekommt den Wert aus der ts file, Code wird nicht beeinflusst.
```ts
// TypeScript
name: string = "John";
```

```html
<!-- HTML -->
<p>Hello {{ name }}</p>
```


## 2. Property Binding:

ist so wie interpolation einseitig, verbindet den code aber mit HTML-Element-Eigenschaften, z. B. `src`, `value``,...
Example 1:
```ts
// TypeScript
imageUrl = 'logo.png';
```

```html
<!-- HTML -->
<img [src]="imageUrl">
```


Angular setzt automatisch src="logo.png" im HTML.
Ändert sich imageUrl im Code, ändert sich auch das Bild.


Example 2:
```css
/* CSS */
.color1{
    color: red;
}

.color2{
    color: blue;
};
```

```ts
// TypeScript
color: string = "color2";
```

```html
<!-- HTML -->
<p [class]="color">
   This is my dashboard. Yay. 
</p>
```




## 3. Event Binding