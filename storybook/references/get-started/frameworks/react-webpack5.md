# Storybook for React with Webpack

Storybook for React & Webpack is a [framework](https://storybook.js.org/docs/contribute/framework.md) that makes it easy to develop and test UI components in isolation for [React](https://react.dev/) applications built with [Webpack](https://webpack.js.org/).

**We recommend using [`@storybook/react-vite`](https://storybook.js.org/docs/get-started/frameworks/react-vite.md)** for most React projects. The Vite-based framework is faster, more modern, and offers better support for testing features.

Use this Webpack-based framework (`@storybook/react-webpack5`) only if you need specific Webpack features not available in Vite.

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

## Configure

### Manually initialized apps

If you're working on an app that was initialized manually, ensure that your app has [react-dom](https://www.npmjs.com/package/react-dom) included as a dependency. Failing to do so can lead to unforeseen issues with Storybook and your project.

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

| `typescript.reactDocgen`    | Packages to install                                                                                                                                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `'react-docgen'` (default)  | `react-docgen`                                                                                                                                      |
| `'react-docgen-typescript'` | `@storybook/react-docgen-typescript-plugin@1.0.6--canary.9.0c3f3b7.0` (this exact version; its `latest` tag is older) and `react-docgen-typescript` |

When a docgen package is missing, Storybook stops and prints the install command. To run without docgen instead, set `typescript.reactDocgen: false`.

Projects on TypeScript 7.0 cannot use server-side docgen. Upgrade to TypeScript 7.1 or newer, as described in [TypeScript 7](https://storybook.js.org/docs/configure/integration/typescript.md#typescript-7).

## FAQ

### How do I manually install the React Webpack framework?

First, install the framework:

```shell
npm install --save-dev @storybook/react-webpack5
```

```shell
pnpm add --save-dev @storybook/react-webpack5
```

```shell
yarn add --dev @storybook/react-webpack5
```

Next, install and register your appropriate compiler addon, depending on whether you're using SWC (recommended) or Babel:

```sh
npx storybook@latest add @storybook/addon-webpack5-compiler-swc
```

```sh
pnpm --allow-build=esbuild dlx storybook@latest add @storybook/addon-webpack5-compiler-swc
```

```sh
yarn dlx storybook@latest add @storybook/addon-webpack5-compiler-swc
```

or

```sh
npx storybook@latest add @storybook/addon-webpack5-compiler-babel
```

```sh
pnpm --allow-build=esbuild dlx storybook@latest add @storybook/addon-webpack5-compiler-babel
```

```sh
yarn dlx storybook@latest add @storybook/addon-webpack5-compiler-babel
```

More details can be found in the [Webpack builder docs](https://storybook.js.org/docs/builders/webpack.md#compiler-support).

Finally, update your `.storybook/main.js|mjs|ts` to change the framework property:

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  // ...
  framework: '@storybook/react-webpack5', // 👈 Add this
});
```

```ts
// .storybook/main.ts — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade

const config: StorybookConfig = {
  // ...
  framework: '@storybook/react-webpack5', // 👈 Add this
};

export default config;
```

### How do I migrate to the React Vite framework?

Please refer to the [migration instructions for `@storybook/react-vite`](https://storybook.js.org/docs/get-started/frameworks/react-vite.md#how-do-i-migrate-from-the-react-webpack-framework).

## API

### Options

You can pass an options object for additional configuration if needed:

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: {
    name: '@storybook/react-webpack5',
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
    name: '@storybook/react-webpack5',
    options: {
      // ...
    },
  },
};

export default config;
```

#### `builder`

Type: `Record<string, any>`

Configure options for the [framework's builder](https://storybook.js.org/docs/api/main-config/main-config-framework.md#optionsbuilder). For this framework, available options can be found in the [Webpack builder docs](https://storybook.js.org/docs/builders/webpack.md).
