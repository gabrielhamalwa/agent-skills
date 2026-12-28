# features

Parent: [main.js|mjs|ts configuration](https://storybook.js.org/docs/api/main-config/main-config.md)

Type:

```ts
{
  actions?: boolean;
  babelRemoveBugfixes?: boolean; // webpack only
  backgrounds?: boolean;
  componentsManifest?: boolean;
  controls?: boolean;
  developmentModeForBuild?: boolean;
  docgenServer?: boolean;
  experimentalCodeExamples?: boolean;
  experimentalLiveServerSnippets?: boolean;
  experimentalTestSyntax?: boolean;
  highlight?: boolean;
  interactions?: boolean;
  measure?: boolean;
  outline?: boolean;
  sidebarOnboardingChecklist?: boolean;
  menuOnboardingChecklist?: boolean;
  toolbars?: boolean;
  viewport?: boolean;
}
```

```ts
{
  actions?: boolean;
  babelRemoveBugfixes?: boolean; // webpack only
  backgrounds?: boolean;
  controls?: boolean;
  developmentModeForBuild?: boolean;
  highlight?: boolean;
  interactions?: boolean;
  measure?: boolean;
  outline?: boolean;
  sidebarOnboardingChecklist?: boolean;
  menuOnboardingChecklist?: boolean;
  toolbars?: boolean;
  viewport?: boolean;
}
```

Enables Storybook's additional features.

## `actions`

Type: `boolean`

Default: `true`

Enable the [Actions](https://storybook.js.org/docs/essentials/actions.md) feature.

## `babelRemoveBugfixes`

(⚠️ **Webpack builder only**)

Type: `boolean`

Disable the `bugfixes` option in `@babel/preset-env` for Webpack builder. This option was removed in Babel 8 and now causes Babel to throw an error. Set this to `true` if you use Babel 8 and Storybook fails to detect your Babel version.

## `backgrounds`

Type: `boolean`

Default: `true`

Enable the [Backgrounds](https://storybook.js.org/docs/essentials/backgrounds.md) feature.

## `componentsManifest`

Type: `boolean`

Default: `true` for React, Angular Vite, Vue 3 Vite, Svelte, Web Components Vite, and `storybook-solidjs-vite`

Generate [manifests](https://storybook.js.org/docs/ai/reference/manifests.md), used by the [MCP server](https://storybook.js.org/docs/ai/reference/mcp-server.md).

With the default [`docgenServer`](#docgenserver), manifests use a ref-based format with per-component JSON snapshots for faster MCP loading.

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    componentsManifest: true,
  },
});
```

```ts
// .storybook/main.ts — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade
// Replace your-framework with the framework you are using, e.g. react-vite, nextjs, nextjs-vite, etc.

const config: StorybookConfig = {
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    componentsManifest: true,
  },
};

export default config;
```

## `controls`

Type: `boolean`

Default: `true`

Enable the [Controls](https://storybook.js.org/docs/essentials/controls.md) feature.

## `developmentModeForBuild`

Type: `boolean`

Set `NODE_ENV` to `'development'` in built Storybooks for better testing and debugging capabilities.

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    developmentModeForBuild: true,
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
  features: {
    developmentModeForBuild: true,
  },
};

export default config;
```

## `experimentalCodeExamples`

(⚠️ **Experimental**)

Type: `boolean`

Prefer [`docgenServer`](#docgenserver), which supersedes this flag. It also reads the stories source file, gives faster and more accurate docgen, and lets snippets follow the Controls table (see [`experimentalLiveServerSnippets`](#experimentalliveserversnippets)).

Enable the new code example generation method for React components (as seen in the story previews in an [autodocs](https://storybook.js.org/docs/writing-docs/autodocs.md) page).

Unlike the current implementation, this method reads the actual stories source file, which is faster to generate, more readable, and more accurate. However, they are not dynamic: they won't update if you change values in the Controls table.

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    experimentalCodeExamples: true,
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
  features: {
    experimentalCodeExamples: true,
  },
};

export default config;
```

## `docgenServer`

Type: `boolean`

Default: `true` for React and Vue 3 when the `typescript` package is installed, and for Svelte with TypeScript 5.9 or 6; `true` for `@storybook/angular-vite`, `@storybook/web-components-vite`, and community frameworks that support the docgen server; `false` for other frameworks.

When the `typescript` package is not installed, React falls back to builder docgen only when `react-docgen` is installed. Otherwise, Controls and the Docs args table show no props.

Enable server-side docgen. Storybook extracts component metadata on the dev server using the TypeScript Language Service instead of injecting docgen into the preview bundle. This provides faster startup, more accurate [Controls](https://storybook.js.org/docs/essentials/controls.md) and ArgTypes tables in [autodocs](https://storybook.js.org/docs/writing-docs/autodocs.md), and improved code snippets in docs and the Code panel. [Manifests](https://storybook.js.org/docs/ai/reference/manifests.md) and the [MCP server](https://storybook.js.org/docs/ai/reference/mcp-server.md) use an optimized, ref-based format that loads faster for AI agents.

Snippets follow the Controls table by default. To keep them static, see [`experimentalLiveServerSnippets`](#experimentalliveserversnippets).

When enabled, you do not need [`experimentalCodeExamples`](#experimentalcodeexamples) because snippet generation is handled by the server-side story-docs service.

To use the legacy builder-based docgen path, turn the server off:

```ts
// .storybook/main.ts — CSF 4

export default defineMain({
  framework: '@storybook/react-vite',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    docgenServer: false,
  },
});
```

```ts
// .storybook/main.ts — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade

const config: StorybookConfig = {
  framework: '@storybook/react-vite',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    docgenServer: false,
  },
};

export default config;
```

Server-side docgen replaces React's `typescript.reactDocgen`, and the `framework.options.docgen` option of Vue and Svelte.
There is no translation for `reactDocgenTypescriptOptions`, including `propFilter`. A custom Vue docgen `tsconfig` carries over as [`typescript.docgenTsconfig`](https://storybook.js.org/docs/api/main-config/main-config-typescript.md#docgentsconfig).
Set `docgenServer: false` if your project depends on those settings.

On `@storybook/angular-vite`, `framework.options.compodoc: false` only prevents Compodoc from running on the legacy path. It does not turn off `docgenServer`; use the feature option for that.

## `experimentalLiveServerSnippets`

(⚠️ **Experimental**)

Type: `boolean`

Default: `true`

Make story snippets follow the Controls table. When you change a control, the snippet in the Code panel, the Canvas **Show code** view, and the MDX `<Source>` block show the new arg values. This needs [`docgenServer`](#docgenserver).

If a snippet cannot follow a changed arg, Storybook shows the static snippet with a warning.

Manifests and the MCP server always read the static snippet, with the args written in the story file.

To keep snippets static, turn the feature off:

```ts
// .storybook/main.ts — CSF 4

export default defineMain({
  framework: '@storybook/react-vite',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    experimentalLiveServerSnippets: false,
  },
});
```

```ts
// .storybook/main.ts — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade

const config: StorybookConfig = {
  framework: '@storybook/react-vite',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    experimentalLiveServerSnippets: false,
  },
};

export default config;
```

## `experimentalTestSyntax`

(⚠️ **Experimental**)

Type: `boolean`

Enable the [experimental `.test` method with the CSF 4 format](https://storybook.js.org/docs/writing-stories/csf/api.md#storytest).

```ts
// .storybook/main.js|mjs|ts
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    experimentalTestSyntax: true,
  },
});
```

## `highlight`

Type: `boolean`

Default: `true`

Enable the [Highlight](https://storybook.js.org/docs/essentials/highlight.md) feature.

## `interactions`

Type: `boolean`

Default: `true`

Enable the [Interactions](https://storybook.js.org/docs/writing-tests/interaction-testing.md#debugging-interaction-tests) feature.

## `measure`

Type: `boolean`

Default: `true`

Enable the [Measure](https://storybook.js.org/docs/essentials/measure-and-outline.md#measure) feature.

## `menuOnboardingChecklist`

Type: `boolean`

Default: `true`

Enable a link to the onboarding guide in the menu.

## `outline`

Type: `boolean`

Default: `true`

Enable the [Outline](https://storybook.js.org/docs/essentials/measure-and-outline.md#outline) feature.

## `sidebarOnboardingChecklist`

Type: `boolean`

Default: `true`

Enable the onboarding checklist sidebar widget.

## `viewport`

Type: `boolean`

Default: `true`

Enable the [Viewport](https://storybook.js.org/docs/essentials/viewport.md) feature.
