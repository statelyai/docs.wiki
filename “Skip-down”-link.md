Our docs pages are very long, and sometimes its useful to be able to skip to further down on the page. We use the skip down link component to help our readers skip past Stately Studio content to get to XState content.

![Example of a skip down link which is centered, with a horizontal line running behind the link and down arrows on either side of the text.](https://github.com/statelyai/docs/assets/266663/3e3efde6-7ace-491b-b81d-9c8b9612fa95)

- `text`: The link’s text. Make it descriptive!
- `link`: Link to the content. Both absolute URLs and IDs are accepted.

```mdx
<SkipDownLink
  text="Jump to learning more about context in XState"
  link="#initial-context"
/>
```