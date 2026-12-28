# Code panel

Code Panel is a replacement for the [Storysource addon](https://storybook.js.org/addons/@storybook/addon-storysource), which was [discontinued in Storybook 9](https://github.com/storybookjs/storybook/blob/next/MIGRATION.md#storysource-addon-removed).

The Code panel renders a story’s source code when viewing that story in the canvas. Any [args](https://storybook.js.org/docs/writing-stories/args.md) defined in the story are replaced with their values in the output.

![Code panel showing story's source code](../_assets/writing-docs/code-panel.png)

## Usage

The Code panel is enabled by default when `@storybook/addon-docs` is installed. To disable it for all stories, set `parameters.docs.codePanel` to `false` in `.storybook/preview.*`.

```ts
// .storybook/preview.ts|tsx — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, vue3-vite, angular, sveltekit, etc.)

export default definePreview({
  addons: [/* ... */],
  parameters: {
    docs: {
      codePanel: false,
    },
  },
});
```

```ts
// .storybook/preview.ts|tsx — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade
// Replace your-framework with the framework you are using (e.g., react-vite, vue3-vite, angular, etc.)

const preview: Preview = {
  parameters: {
    docs: {
      codePanel: false,
    },
  },
};

export default preview;
```

You can override this setting at the component or story level. Set it to `true` to enable the panel or `false` to disable it:

```ts
// Button.stories.ts|tsx — CSF 4

const meta = preview.meta({
  component: Button,
  parameters: {
    docs: {
      // 👇 Enable Code panel for all stories in this file
      codePanel: true,
    },
  },
});

// 👇 This story will display the Code panel
export const Primary = meta.story({
  args: {
    children: 'Button',
  },
});

export const Secondary = meta.story({
  args: {
    children: 'Button',
    variant: 'secondary',
  },
  parameters: {
    docs: {
      // 👇 Disable Code panel for this specific story
      codePanel: false,
    },
  },
});
```

```ts
// Button.stories.ts|tsx — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade

const meta = {
  component: Button,
  parameters: {
    docs: {
      // 👇 Enable Code panel for all stories in this file
      codePanel: true,
    },
  },
} satisfies Meta<typeof Button>;
export default meta;

type Story = StoryObj<typeof meta>;

// 👇 This story will display the Code panel
export const Primary: Story = {
  args: {
    children: 'Button',
  },
};

export const Secondary: Story = {
  args: {
    children: 'Button',
    variant: 'secondary',
  },
  parameters: {
    docs: {
      // 👇 Disable Code panel for this specific story
      codePanel: false,
    },
  },
};
```

## Configuration

Code panel renders the same snippet as the [Source docs block](https://storybook.js.org/docs/api/doc-blocks/doc-block-source.md), which is also used in [Autodocs](https://storybook.js.org/docs/writing-docs/autodocs.md) pages. The snippet is customizable and reuses the [Source configuration parameters](https://storybook.js.org/docs/api/doc-blocks/doc-block-source.md#source).
