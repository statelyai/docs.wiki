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


## Admonitions (tip boxes)

Admonitions are a way to draw attention to special types of content including tips and warnings. These boxes have borders, background colors and icons representing the type of content.

### Default admonitions

These admonitions come default with Docusaurus, but have custom markup and styling.

#### Tip

![The tip icon has a bulb icon and a grey background.](https://github.com/statelyai/docs/assets/266663/fc413bf9-8abc-4d6f-9d33-f759536b8eea)

```
:::tip

This is a tip admonition with no heading.

:::
```

#### Caution

![The caution tip has an exclamation icon and an orange background.](https://github.com/statelyai/docs/assets/266663/966952a6-3259-40f9-989a-38963ae852a4)

```
:::caution

## Warning

This is a caution admonition with an h2 heading.

:::
```

#### Note

![The note tip has a paperclip icon and a grey background.](https://github.com/statelyai/docs/assets/266663/c64661e0-1c70-49a1-9784-cff79cd9478a)

```
:::note

This is a note admonition with no heading.

:::
```

#### Danger

![The danger tip has a warning icon and a red background.](https://github.com/statelyai/docs/assets/266663/5c234dc1-b00c-4fc1-8114-6be53182b384)

```
:::danger

### Danger

This is a danger admonition with an h3 heading.

:::
```

#### Info

![The info tip has an i icon and a grey background.](https://github.com/statelyai/docs/assets/266663/ffd8524c-cd2d-40e6-98e1-17cf983327fe)

```
:::info

This is an info admonition with no heading.

:::
```

### Stately custom admonitions

These are custom admonitions created for Stately.

#### Stately/Studio

![The Studio tip has a Stately icon and a grey background.](https://github.com/statelyai/docs/assets/266663/2a79dbc1-bb32-4f38-9d3c-ccc2abb6046c)

```
:::studio

This is a studio admonition with no heading.

:::
```

#### XState

![The XState tip has an XState icon and a blue background.](https://github.com/statelyai/docs/assets/266663/a91b7867-d306-4d96-ab33-ee3a86797fdf)

```
:::xstate

## How its done in XState

This is an XState admonition with an h2 heading.

:::
```

![The XState warning has an XState icon and a red background.](https://github.com/statelyai/docs/assets/266663/98fb874d-d057-4ca9-a9a3-fd1f694fbe35)


```
:::warningxstate

## XState v5 Alpha

`X feature` is only available in XState version 5. [Check out XState v5 Alpha on NPM](https://www.npmjs.com/package/xstate/v/5.0.0-alpha.1).

:::
```

#### TypeScript

![The TypeScript tip has the TypeScript icon and a blue background.](https://github.com/statelyai/docs/assets/266663/1581fe39-5981-48eb-9af3-5269c731fb2d)

```
:::typescript

This is a TypeScript admonition with no heading.

:::
```

#### New

![The New tip has a party popper icon and a green background.](https://github.com/statelyai/docs/assets/266663/a666864b-e651-4f85-a638-c4c1dfcaf9d7)

```
:::new

This is a new admonition with no heading.

:::
```

#### Video

![The video tip has a play icon and a grey background.](https://github.com/statelyai/docs/assets/266663/4ebfd911-a457-43c5-aa1e-5df442bc7775)

```
:::video

This is a video admonition with no heading.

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