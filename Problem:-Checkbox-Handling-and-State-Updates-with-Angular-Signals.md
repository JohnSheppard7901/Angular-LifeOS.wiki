# 

## Context / Problem

I wanted to toggle the `done` state of a todo item using a checkbox.

At first:
- the checkbox visually changed
- but the `click` event did not fire
- or the UI did not update
- `ngClass` did not react to the change

This led to learning several new Angular concepts at once:
- checkbox bindings
- input events
- signals and immutable state updates

---

## 1. Checkbox Property Binding: `[checked]`

'`[checked]="todo.done"`'

- `[checked]` is **property binding**
- it binds the checkbox state to a boolean value
- the checkbox becomes **state-driven**
- the DOM does not manage its own state

Important idea:
> The checkbox reflects the state, it does not own the state.

---

## 2. Input Events: `(change)` vs `(click)`

'`(change)="toggleDone(todo.id)"`'

### Difference between the events

- `(click)`
  - fires on a mouse click
  - depends on where exactly the click happens
  - unreliable for checkboxes

- `(change)`
  - fires when the **value of the input changes**
  - works even when the checkbox is toggled via a label
  - reliable and recommended for form controls

### Rule

> For checkboxes in Angular, always use `(change)`, not `(click)`.

---

## 3. Correct Checkbox Setup

```html
<input
  type="checkbox"
  class="form-check-input"
  [checked]="todo.done"
  (change)="toggleDone(todo.id)"
>
```

This setup ensures:
- the checkbox shows the current state
- state changes are handled in TypeScript
- Angular change detection works correctly

---

## 4. Why Direct Mutation Does Not Work with Signals

### Incorrect approach

```ts
let todo = this.todos().find(t => t.id === id);
todo.done = !todo.done;
```

Problems:
- `todos` is a **signal**
- Angular does not track deep mutations
- changing an object property does not trigger re-rendering


## 5. Correct Signal Update (Immutable State)

### Correct implementation

```ts
toggleDone(id: number) {
  this.todos.update(todos =>
    todos.map(todo =>
      todo.id === id
        ? { ...todo, done: !todo.done }
        : todo
    )
  );
}
```

What happens here:
- `update()` sets a **new signal value**
- `map()` creates a **new array**
- `{ ...todo, done: !todo.done }` creates a **new object**
- Angular detects the change and re-renders the UI

---

## 6. Explanation of the Syntax (New Concepts)

### Arrow function

```ts
todos => ...
```

- `todos` is the current value of the signal
- the function returns the new state

---

### `map()`

```ts
todos.map(todo => ...)
```

- iterates over all todos
- returns a new array
- each todo is either:
  - updated (if the id matches)
  - or returned unchanged

---

### Ternary operator

```ts
condition ? valueIfTrue : valueIfFalse
```

Used here as:

```ts
todo.id === id
  ? { ...todo, done: !todo.done }
  : todo
```

Meaning:
- if the todo has the matching id → toggle `done`
- otherwise → keep the todo as-is

---

## 7. Key Takeaways

- Templates display state, they do not change it
- Checkboxes should use `(change)`, not `(click)`
- Signals must not be mutated directly
- State updates must be immutable
- New array + new object = UI update
