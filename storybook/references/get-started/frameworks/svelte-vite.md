# Storybook for Svelte with Vite

Storybook for Svelte & Vite is a [framework](https://storybook.js.org/docs/contribute/framework.md) that makes it easy to develop and test UI components in isolation for applications using [Svelte](https://svelte.dev/) built with [Vite](https://vitejs.dev/).

## Install

To install Storybook in an existing Svelte project, run this command in your project's root directory:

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

## Writing native Svelte stories

The Svelte frameworks ship with built-in support for writing stories for your Svelte components using the template syntax, via Svelte CSF.

## Component documentation

Storybook 11 reads Svelte component props on the server by default, with [`svelte2tsx`](https://github.com/sveltejs/language-tools/tree/master/packages/svelte2tsx) and [`typescript`](https://storybook.js.org/docs/configure/integration/typescript.md) 5.9 or 6 (including in JavaScript projects, where it reads JSDoc comments). New projects need no docgen configuration.

The docgen engine generates [controls](https://storybook.js.org/docs/essentials/controls.md) and [documentation](https://storybook.js.org/docs/writing-docs/autodocs.md). When it runs on the server, docgen also improves [skill output](https://storybook.js.org/docs/ai/skills/component-docs.md).

The Storybook 10 builder-based docgen is still available, but it is deprecated. It will be removed in Storybook 12. To use it, set [`features.docgenServer: false`](https://storybook.js.org/docs/api/main-config/main-config-features.md#docgenserver) in your main config. See the [`docgen`](#docgen) option.

Projects on TypeScript 7 get no docgen, because both server-side and builder-based docgen need TypeScript 5.9 or 6. See [TypeScript 7](https://storybook.js.org/docs/configure/integration/typescript.md#typescript-7) to install TypeScript 6 and 7 side by side.

## FAQ

### How do I manually install the Svelte framework?

First, install the framework:

Then, update your `.storybook/main.js|mjs|ts` to change the framework property:

## API

### Options

You can pass an options object for additional configuration if needed:

The available options are:

#### `builder`

Type: `Record<string, any>`

Configure options for the [framework's builder](https://storybook.js.org/docs/api/main-config/main-config-framework.md#optionsbuilder). For this framework, available options can be found in the [Vite builder docs](https://storybook.js.org/docs/builders/vite.md).

#### `docgen`

Type: `boolean`

Default: `true`

Turns builder docgen on or off. Builder docgen reads your components in the Vite build, and Storybook only uses it when [`docgenServer`](https://storybook.js.org/docs/api/main-config/main-config-features.md#docgenserver) is off. Like the server, it needs a usable `typescript` package. `docgenServer` is on by default, so this option has no effect unless you turn the server off. See [Component documentation](#component-documentation).

Builder docgen is deprecated and will be removed in Storybook 12. Storybook warns when it runs, because your `.storybook/main.ts` sets `docgenServer: false`. Remove that setting to use server-side docgen.

To turn docgen off completely, turn off both `docgenServer` and builder docgen:

##### When to turn docgen off completely

Turning docgen off can improve build performance for large projects, but [argTypes won't be inferred automatically](https://storybook.js.org/docs/api/arg-types.md#automatic-argtype-inference), which will prevent features like [Controls](https://storybook.js.org/docs/essentials/controls.md) and [docs](https://storybook.js.org/docs/writing-docs/autodocs.md) from working as expected. To use those features, you will need to [define `argTypes` manually](https://storybook.js.org/docs/api/arg-types.md#manually-specifying-argtypes).
