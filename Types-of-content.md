## How-tos

How-to tutorials are easiest to understand when they’re concise and formatted consistently.

### Use numbered list items for each step

Break tutorials into short numbered list items to help readers understand how many steps are required, and the order in which to take them.

```mkdown

#### How to import code to overwrite your machine from the code panel

1. Open the **Code** panel from the right tool menu.
2. Use the **Import** button to open the importer.
3. Paste or type your machine code into the text area.
4. Use the **Import** button to import your machine, overwriting your current machine.

```

### Show icons and describe them in text

We use a lot of icons in the Studio and they’re useful visual markers for new users. Use the icon in tutorials where possible, and also describe them in text for clarity.

```

2. Use the **...** triple dot icon alongside a machine to open the machine options menu.

```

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

## Images

We mostly use images for screenshots of the Stately Studio.

### `ThemedImage`

We use the Docusaurus `ThemedImage` component to display light mode and dark mode images in the docs. If a page doesn’t yet have any `ThemedImage` components, we first need to import the components underneath the page title:

```mdx
---
title: Initial states
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';
```

Then we use the `ThemedImage` component wherever we want the image to display on the page:

```mdx
In our video player, paused is the initial state because the video player is paused by default and requires user interaction to start playing.

<p>
<ThemedImage
  alt="State machine with an initial state of Paused, transitioning through a Play event to the Playing state. From the Playing state back to the Paused state is a Pause event."
  sources={{
    light: useBaseUrl('/states/initial-states/initial-states.png'),
    dark: useBaseUrl('/states/initial-states/initial-states-dm.png'),
  }}
/>
</p>

[View this machine in the Stately Studio](https://stately.ai/registry/editor/e13bef2b-bb13-4465-96ac-0bc25340688e?machineId=3ebc8874-2294-480b-a06e-74845337cd8d).
```

### Image location

We then add the images to the `static` folder, using the same folder structure as the docs pages. For example, this is the docs folder structure for the initial states page file:

```
- docs
- - states
- - - initial-states.mdx
```

And so the images for the initial states page are stored in the same folder structure inside the `static` folder:

```
- static
- - states
- - - initial-states
- - - - image.png
```

### Studio screenshots

We may be able to automate this more efficiently in the future!

For Studio screenshots, screenshot the relevant part of the machine:

- In both light and dark mode
- Studio zoom level of 100%
- @2x resolution
- minumum width 700px, increase browser zoom if the detail doesn’t fill half the available width of 700px
- any height

Compress the screenshots using ImageOptim or another compression script/app.

Save the screenshots with the name of the feature, with the `-dm` suffix for the dark mode version. For example:

- initial-state.png
- initial-state-dm.png

### Using share image URLs from the Studio Editor

When we want to share images of machines, we can use share image URLs instead of using screenshots.

Use the Docusaurus `ThemedImage` component as above. If a page doesn’t yet have any `ThemedImage` components, we first need to import the `ThemedImage` component underneath the page title. We do not need the `useBaseUrl` component if we’re only using share image URLs.

```mdx
---
title: Initial states
---

import ThemedImage from '@theme/ThemedImage';
```

Then we use the `ThemedImage` component wherever we want the image to display on the page:

```mdx
In our video player, paused is the initial state because the video player is paused by default and requires user interaction to start playing.

<p>
<ThemedImage
  alt="State machine with an initial state of Paused, transitioning through a Play event to the Playing state. From the Playing state back to the Paused state is a Pause event."
  sources={{
    light: 'https://stately.ai/registry/machines/3ebc8874-2294-480b-a06e-74845337cd8d.light.png',
    dark: 'https://stately.ai/registry/machines/3ebc8874-2294-480b-a06e-74845337cd8d.dark.png',
  }}
/>
</p>

[View this machine in the Stately Studio](https://stately.ai/registry/editor/e13bef2b-bb13-4465-96ac-0bc25340688e?machineId=3ebc8874-2294-480b-a06e-74845337cd8d).
```