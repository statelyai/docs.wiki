## Code blocks

You can add `code` inline amongst any text using `` backticks.

For code blocks, you can write them in the classic markdown style using backticks, or backticks and language.

    ```
    Here’s some code.
    ```

    ```js
    Here‘s my JS.
    ```

For extra fancy code blocks, you can use [Shiki Twoslash](https://shikijs.github.io/twoslash/):

    ```js twoslash
    This fancy code example will have fancy syntax highlighting and hovering.
    ```

Sometimes you might be using code examples that are fragments of code or have errors. This will cause a compiler error (something like “These errors were not marked as being expected” on build and prevent the docs from being deployed.

If you want your codeblock to be built regardless, you can use `//@noErrors` at the beginning of the Shiki Twoslash code example.

```ts twoslash
// @noErrors
import { actions, createMachine } from 'xstate';

const { pure } = actions;

createMachine({
  context: {
    runBothActions: false,
  },
  entry: pure((context) => {
    if (context.runBothActions) {
      // You can return an array of actions
      return ['action1', 'action2'];
    }
    // Or a single action
    return 'action1';
  }),
});
```

## Admonitions (tip boxes)

Admonitions are a way to draw attention to special types of content including tips and warnings. These boxes have borders, background colors and icons representing the type of content.

### Basic tip

```
:::tip

A basic tip that will be rendered as a paragraph with an i information icon.

:::
```

### Warning tip

```
:::warning 

## Warning: this element is deprecated in v5

A warning tip that will be rendered with a warning icon, an h2 heading, and a paragraph. 
The benefit of using a heading inside the tip is that it will automatically have its own link, 
so folks can link directly to the tip. Headings are highly recommended!

:::
```

### XState tip

```
:::xstate

A special tip that is rendered with an XState icon.

:::
```

### Studio/Stately tip

```
:::studio

A special tip that is rendered with a Stately icon.

:::
```

### TypeScript tip

```
:::typescript

A special tip that is rendered with a TypeScript icon.

:::
```