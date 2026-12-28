# previewHead

Parent: [main.js|mjs|ts configuration](https://storybook.js.org/docs/api/main-config/main-config.md)

Type: `(head: string) => string`

Programmatically adjust the [preview `<head>`](https://storybook.js.org/docs/configure/story-rendering.md#adding-to-head) of your Storybook. Most often used by [addon authors](https://storybook.js.org/docs/addons/writing-presets.md#ui-configuration).

If you don't need to programmatically adjust the preview head, you can add scripts and styles to [`preview-head.html`](https://storybook.js.org/docs/configure/story-rendering.md#adding-to-head) instead.

For example, you can conditionally add scripts or styles, depending on the environment:

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  previewHead: (head) => `
    ${head}
    ${
      process.env.ANALYTICS_ID ? '<script src="https://cdn.example.com/analytics.js"></script>' : ''
    }
  `,
});
```

```ts
// .storybook/main.ts — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade
// Replace your-framework with the framework you are using, e.g. react-vite, nextjs, vue3-vite, etc.

const config: StorybookConfig = {
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  previewHead: (head) => `
    ${head}
    ${
      process.env.ANALYTICS_ID ? '<script src="https://cdn.example.com/analytics.js"></script>' : ''
    }
  `,
};

export default config;
```
