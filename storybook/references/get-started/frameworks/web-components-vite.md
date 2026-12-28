# Storybook for Web components with Vite

Storybook for Web components & Vite is a [framework](https://storybook.js.org/docs/contribute/framework.md) that makes it easy to develop and test UI components in isolation for applications using [Web components](https://www.webcomponents.org/introduction) built with [Vite](https://vitejs.dev/).

## Install

To install Storybook in an existing project, run this command in your project's root directory:

```shell
npm create storybook@latest
```

```shell
pnpm --allow-build=esbuild create storybook@latest
```

```shell
yarn create storybook@latest
```

The installer detects Web components projects via dependencies such as [Lit](https://lit.dev/). If your project uses vanilla Web components, detection fails, and you need to explicitly pass a project type. Use `--type web_components` to install this framework, or `--type html` for the plain HTML framework.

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

### Component documentation

Storybook reads your custom elements and their JSDoc comments, a step called docgen, to generate [controls](https://storybook.js.org/docs/essentials/controls.md) and [documentation](https://storybook.js.org/docs/writing-docs/autodocs.md), and to improve [skill output](https://storybook.js.org/docs/ai/skills/component-docs.md). New projects do not need any docgen configuration.

This framework supports three docgen engines:

| Docgen engine                                                                                                                | Runs         | Status                                        |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------------------------------------- |
| [`@wc-toolkit/cem-generator`](https://www.npmjs.com/package/@wc-toolkit/cem-generator), on your source code                  | Server-side  | Recommended, default                          |
| Your own [Custom Elements Manifest](#custom-elements-manifest), set with [`customElementsManifest`](#customelementsmanifest) | Server-side  | Recommended if your library already ships one |
| Your own manifest, passed to `setCustomElementsManifest()` in your preview file                                              | Browser-side | Deprecated                                    |

The server-side engines need the [`docgenServer`](https://storybook.js.org/docs/api/main-config/main-config-features.md#docgenserver) feature, which is on by default. Server-side docgen is necessary for agent skills to contain docgen information. If you turn server-side docgen off, and do not pass a custom elements manifest, control generation will also be disabled.

### Writing stories

In your story file, set the `component` property to the element's tag name and import the module that defines the element. Storybook then finds the element's attributes, properties, events, slots, CSS custom properties, CSS parts, and CSS states. It uses them to create [controls](https://storybook.js.org/docs/essentials/controls.md) and automatic documentation, and it shows your JSDoc comments as descriptions.

By default, Storybook renders the element from the story's args:

To listen to an event, set its arg to a function:

Each arg key tells Storybook which part of the element to set. Keys for events, slots, CSS parts, and CSS states end in a suffix, so they do not conflict with attribute names:

| Element API         | Arg key                                               | Example                                      | Result                                                          |
| ------------------- | ----------------------------------------------------- | -------------------------------------------- | --------------------------------------------------------------- |
| Attribute           | The attribute name                                    | `heading: 'Hello'`                           | `heading="Hello"`. `true` adds the attribute, `false` omits it. |
| Property            | The property name                                     | `items: ['a', 'b']`                          | `element.items = ['a', 'b']`                                    |
| Event               | `<name>-event`                                        | `'my-change-event': () => {}`                | A listener for the `my-change` event                            |
| Method              | `<name>-method`                                       |                                              | Listed in the docs table only. Nothing is rendered.             |
| Slot                | `<name>-slot`, or `default-slot` for the default slot | `'actions-slot': '<button>Confirm</button>'` | Child content with `slot="actions"`                             |
| CSS part            | `<name>-part`                                         | `'panel-part': 'color: rebeccapurple;'`      | A `::part(panel)` rule                                          |
| CSS state           | `<name>-state`                                        | `'active-state': 'opacity: 0.5;'`            | A `:state(active)` rule                                         |
| CSS custom property | `--<name>`                                            | `'--panel-color': 'teal'`                    | `style="--panel-color: teal"`                                   |

To write the markup yourself, add a `render` function that returns a Lit `html` template:

Storybook finds your elements by following the imports in your story files and preview file. If it cannot find or read an element, the Controls table shows a message, as will agents using the Storybook's [AI tools](https://storybook.js.org/docs/ai.md). The build does not fail.

A story file with no `component` defined gets no automatic controls. The `Button`, `Header`, and `Page` example stories that Storybook adds to a new project work this way: they render through a template function, and the Code panel shows the story's source code.

### Code snippets

[Autodocs](https://storybook.js.org/docs/writing-docs/autodocs.md) and the [Code panel](https://storybook.js.org/docs/writing-docs/code-panel.md) show a snippet that Storybook generates from your story. When your project depends on `lit`, the snippet is a Lit template by default. Otherwise, it is plain HTML (see below). For a story that uses args, it is one element with its attributes and slot content, plus a `<style>` block when needed. For example, the `Basic` story above becomes:

```js
html`<style>
    lit-slots-and-css::part(panel) {
      color: rebeccapurple;
    }
  </style>
  <lit-slots-and-css heading="Hello" style="--slot-panel-color: teal;">
    Body <b>text</b>
    <button slot="actions">Confirm</button>
  </lit-slots-and-css>`;
```

For a story with a `render` function, the snippet is the Lit template with the arg values filled in.

To choose the format yourself, set the [`codeSnippetFormat`](#codesnippetformat) option to `'lit'` or `'html'`. An HTML snippet sets properties and adds event listeners in a `<script>` after the element. That script runs once the element is in the page, so an element that reads a property in `connectedCallback` sees its default value there when you paste the snippet elsewhere. A story whose `render` function Storybook can read still shows its Lit template.

Some values cannot be read from your story file, such as a variable declared in it. In those cases, Storybook prints the code as written and shows a warning above the snippet. An HTML snippet leaves out such code in a slot or in an attribute that no property backs, and code its classic `<script>` cannot run as written, such as TypeScript syntax or `import.meta`. When its `<script>` reads a name from your story file, such as an import, the warning names it, because the page you paste the snippet into must define it too. To write the snippet yourself, set `parameters.docs.source.code`. To hide it, set that parameter to `null`. For all options, see the [Source block](https://storybook.js.org/docs/api/doc-blocks/doc-block-source.md) API.

### Custom Elements Manifest

A [Custom Elements Manifest](https://github.com/webcomponents/custom-elements-manifest) is optional. If your project already has one, you can tell Storybook where to find it. Storybook then reads the elements in the manifest from the manifest instead of from your source code:

If you do not set this option, Storybook uses the `customElements` field in your `package.json`, if it exists. This option replaces the runtime `setCustomElementsManifest()` call, which is deprecated and will be removed in Storybook 12.

If you generate the manifest with `@custom-elements-manifest/analyzer`, enable the plugin for your library, such as `--litelement` for Lit. Without it, the manifest does not include attributes that you declare with decorators.

## FAQ

### How do I use Stencil with static Storybook builds?

If you register Stencil components with `defineCustomElements()` from the generated loader, enable Stencil's import injection so Vite can include the lazy-loaded component entry files in the static Storybook build.

For Stencil 4.26 and later:

```ts title="stencil.config.ts"

export const config: Config = {
  extras: {
    enableImportInjection: true,
  },
};
```

For older Stencil versions, use `experimentalImportInjection: true` instead.

### How do I manually install the Web Components framework?

First, install the framework:

Then, update your `.storybook/main.js|mjs|ts` to change the framework property:

## API

### Options

You can pass an options object for additional configuration if needed:

The available options are:

#### `customElementsManifest`

Type: `string | string[]`

Default: The `customElements` field in your `package.json`. If that field does not exist, Storybook reads all elements from your source code.

The path to one or more Custom Elements Manifest files, relative to the Storybook configuration directory. Storybook reads the elements in these files from the manifest. It reads all other elements from your source code.

#### `codeSnippetFormat`

Type: `'auto' | 'lit' | 'html'`

Default: `'auto'`

The language of the [code snippets](#code-snippets) Storybook generates for stories that render the component from their args. `'lit'` prints a Lit template. `'html'` prints the element as HTML, with a `<script>` for its properties and event listeners. `'auto'` prints Lit when the `package.json` nearest to your Storybook configuration directory lists `lit` in its `dependencies`, `devDependencies` or `peerDependencies`, and HTML otherwise.

#### `builder`

Type: `Record<string, any>`

Configure options for the [framework's builder](https://storybook.js.org/docs/api/main-config/main-config-framework.md#optionsbuilder). For this framework, available options can be found in the [Vite builder docs](https://storybook.js.org/docs/builders/vite.md).
