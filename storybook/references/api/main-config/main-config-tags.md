# tags

Parent: [main.js|mjs|ts configuration](https://storybook.js.org/docs/api/main-config/main-config.md)

Type: `{ [tagName: string]: { defaultFilterSelection?: 'include' | 'exclude', hideFromSidebar?: boolean, hideFromAutodocs?: boolean, hideFromFilterPanel?: boolean } }`

Define custom [tags](https://storybook.js.org/docs/writing-stories/tags.md) for your stories, or alter the default configuration of built-in tags.

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  tags: {
    // 👇 Define a custom tag named "experimental"
    experimental: {
      defaultFilterSelection: 'exclude', // Or 'include'
    },
  },
});
```

```ts
// .storybook/main.ts — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade
// Replace your-framework with the framework you are using, e.g. react-vite, nextjs, vue3-vite, etc.

const config: StorybookConfig = {
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  tags: {
    // 👇 Define a custom tag named "experimental"
    experimental: {
      defaultFilterSelection: 'exclude', // Or 'include'
    },
  },
};

export default config;
```

## `[tagName]`

Type: `string`

The name of the tag. This can be any static (i.e. not created dynamically) string, either a built-in tag or a custom tag of your own design.

### `[tagName].defaultFilterSelection`

Type: `'include' | 'exclude'`

Set the default filter selection state for a tag in the Storybook sidebar. If set to `include`, stories with this tag are selected as included. If set to `exclude`, stories with this tag are selected as excluded, and must be explicitly included by selecting the tag in the sidebar filter menu. If not set, the tag has no default selection.

### `[tagName].hideFromSidebar`

Type: `boolean`

Remove stories with this tag from the sidebar. The filter menu cannot bring them back. This is stronger than `defaultFilterSelection: 'exclude'`, which the user can clear.

### `[tagName].hideFromAutodocs`

Type: `boolean`

Remove stories with this tag from autodocs pages.

### `[tagName].hideFromFilterPanel`

Type: `boolean`

Hide this tag from the sidebar filter menu. Stories with the tag stay visible unless `hideFromSidebar` or `hideFromAutodocs` also applies.

A hidden tag can still be an active filter when `defaultFilterSelection` or the URL selects it. The menu then shows an active-filter count and no checkbox for that tag. Do not combine `hideFromFilterPanel` with a default or URL selection for the same tag.

![Filtering by tags](../../_assets/writing-stories/tag-filter.png)
