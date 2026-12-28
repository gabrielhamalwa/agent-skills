# Storybook for React with Vite

Storybook for React & Vite is a [framework](https://storybook.js.org/docs/contribute/framework.md) that makes it easy to develop and test UI components in isolation for [React](https://react.dev/) applications built with [Vite](https://vitejs.dev/).

## Install

To install Storybook in an existing React project, run this command in your project's root directory:

```shell
npm create storybook@latest
```

```shell
pnpm --allow-build=esbuild create storybook@latest
```

```shell
yarn create storybook@latest
```

You can then get started [writing stories](https://storybook.js.org/docs/get-started/whats-a-story.md), [running tests](https://storybook.js.org/docs/writing-tests.md) and [documenting your components](https://storybook.js.org/docs/writing-docs.md). For more control over the installation process, refer to the [installation guide](https://storybook.js.org/docs/get-started/install.md).

### Requirements

## Run Storybook

To run Storybook for a particular project, run the following:

```shell
npm run storybook
```

```shell
pnpm run storybook
```

```shell
yarn storybook
```

To build Storybook, run:

```shell
npm run build-storybook
```

```shell
pnpm run build-storybook
```

```shell
yarn build-storybook
```

You will find the output in the configured `outputDir` (default is `storybook-static`).

## Component documentation

Storybook reads your components' props and JSDoc comments, a step called docgen, to generate [controls](https://storybook.js.org/docs/essentials/controls.md) and [documentation](https://storybook.js.org/docs/writing-docs/autodocs.md), and to improve [skill output](https://storybook.js.org/docs/ai/skills/component-docs.md). New projects need no docgen configuration and no extra packages.

This framework supports three docgen engines:

| Docgen engine             | Runs         | Status                         |
| ------------------------- | ------------ | ------------------------------ |
| `react-component-meta`    | Server-side  | Recommended, AI-ready, default |
| `react-docgen`            | Builder-side | Deprecated                     |
| `react-docgen-typescript` | Builder-side | Deprecated                     |

The Storybook 10 builder-based docgen is still available, but it is deprecated. It will be removed in Storybook 12. To use it:

1. Set [`features.docgenServer: false`](https://storybook.js.org/docs/api/main-config/main-config-features.md#docgenserver) in your main config.
2. Set the package you want to use in [`typescript.reactDocgen`](https://storybook.js.org/docs/api/main-config/main-config-typescript.md#reactdocgen). The default is `'react-docgen'`.
3. Install the packages for that mode in your devDependencies:

| `typescript.reactDocgen`    | Packages to install                                                                     |
| --------------------------- | --------------------------------------------------------------------------------------- |
| `'react-docgen'` (default)  | `react-docgen`                                                                          |
| `'react-docgen-typescript'` | `@joshwooding/vite-plugin-react-docgen-typescript@^0.7.0` and `react-docgen-typescript` |

When a docgen package is missing, Storybook stops and prints the install command. To run without docgen instead, set `typescript.reactDocgen: false`.

Projects on TypeScript 7.0 cannot use server-side docgen. Upgrade to TypeScript 7.1 or newer, as described in [TypeScript 7](https://storybook.js.org/docs/configure/integration/typescript.md#typescript-7).

## FAQ

### How do I migrate from the React Webpack framework?

The `upgrade` command should prompt you to migrate to `@storybook/react-vite` when you run it:

```shell
npx storybook@latest upgrade
```

```shell
pnpm --allow-build=esbuild dlx storybook@latest upgrade
```

```shell
yarn dlx storybook@latest upgrade
```

In case that auto-migration does not work for your project, refer to the manual installation instructions below.

### How do I manually install the React framework?

First, install the framework:

```shell
npm install --save-dev @storybook/react-vite
```

```shell
pnpm add --save-dev @storybook/react-vite
```

```shell
yarn add --dev @storybook/react-vite
```

Then, update your `.storybook/main.js|mjs|ts` to change the framework property:

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  // ...
  // framework: '@storybook/react-webpack5', 👈 Remove this
  framework: '@storybook/react-vite', // 👈 Add this
});
```

```ts
// .storybook/main.ts — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade

const config: StorybookConfig = {
  // ...
  // framework: '@storybook/react-webpack5', 👈 Remove this
  framework: '@storybook/react-vite', // 👈 Add this
};

export default config;
```

## API

### Options

You can pass an options object for additional configuration if needed:

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: {
    name: '@storybook/react-vite',
    options: {
      // ...
    },
  },
});
```

```ts
// .storybook/main.ts — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade

const config: StorybookConfig = {
  framework: {
    name: '@storybook/react-vite',
    options: {
      // ...
    },
  },
};

export default config;
```

#### `builder`

Type: `Record<string, any>`

Configure options for the [framework's builder](https://storybook.js.org/docs/api/main-config/main-config-framework.md#optionsbuilder). For this framework, available options can be found in the [Vite builder docs](https://storybook.js.org/docs/builders/vite.md).
