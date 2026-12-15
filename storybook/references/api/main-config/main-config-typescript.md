# typescript

Parent: [main.js|ts configuration](https://storybook.js.org/docs/api/main-config/main-config.md)

Type:

```ts
{
  check?: boolean;
  checkOptions?: CheckOptions;
  docgenSpecifier?: string;
  docgenTsconfig?: string;
  reactDocgen?: 'react-docgen' | 'react-docgen-typescript' | false;
  reactDocgenTypescriptOptions?: ReactDocgenTypescriptOptions;
  skipCompiler?: boolean;
}
```

```ts
{
  check?: boolean;
  checkOptions?: CheckOptions;
  docgenTsconfig?: string;
  skipCompiler?: boolean;
}
```

```ts
{
  check?: boolean;
  checkOptions?: CheckOptions;
  skipCompiler?: boolean;
}
```

Configures how Storybook handles [TypeScript files](https://storybook.js.org/docs/configure/integration/typescript.md).

## `check`

Type: `boolean`

Optionally run [fork-ts-checker-webpack-plugin](https://github.com/TypeStrong/fork-ts-checker-webpack-plugin). Note that because this uses a Webpack plugin, it is only available when using the [Webpack builder](https://storybook.js.org/docs/builders/webpack.md).

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  typescript: {
    check: true,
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
  typescript: {
    check: true,
  },
};

export default config;
```

## `checkOptions`

Type: `CheckOptions`

Options to pass to `fork-ts-checker-webpack-plugin`, if [enabled](#check). See [docs for available options](https://github.com/TypeStrong/fork-ts-checker-webpack-plugin/blob/v4.1.6/README.md#options).

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-webpack5, nextjs, nextjs-webpack5)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  typescript: {
    check: true,
    checkOptions: {
      eslint: true,
    },
  },
});
```

```ts
// .storybook/main.ts — CSF 3
// ⚠️ CSF versions 1, 2, and 3 will be removed in a future version of Storybook. Upgrade to CSF 4: https://storybook.js.org/docs/11/writing-stories/csf/upgrade
// Replace your-framework with the framework you are using, e.g. react-webpack5, nextjs, etc.

const config: StorybookConfig = {
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  typescript: {
    check: true,
    checkOptions: {
      eslint: true,
    },
  },
};

export default config;
```

## `docgenSpecifier`

Type: `string`

Default: `'typescript'`

The TypeScript package that Storybook loads to read your component types for Controls and the Docs args table. Storybook resolves it as if your main config imported it, so the value is a package name, a `file:` URL, or a path to the package's folder, absolute or relative to the config directory. Do not include a subpath such as `/sync`. For Angular, `@storybook/angular-vite` reads this option. Only server-side docgen (`features.docgenServer`, on by default) reads it. Builder docgen ignores it.

Storybook reads the package's version and uses the API that version has: the compiler API of TypeScript 5.9 and 6, or the API of TypeScript 7.1 and newer, which is faster. TypeScript 7.0 has neither.

Set this option when the `typescript` package must stay on TypeScript 6, for example because Angular's compiler or `typescript-eslint` requires it, and you install TypeScript 7.1 or newer under another name. The [TypeScript 7 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) recommends this side-by-side setup in `package.json`:

```json
{
  "devDependencies": {
    "@typescript/native": "npm:typescript@^7.1",
    "typescript": "npm:@typescript/typescript6@^6.0.2"
  }
}
```

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  typescript: {
    docgenSpecifier: '@typescript/native',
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
  typescript: {
    docgenSpecifier: '@typescript/native',
  },
};

export default config;
```

## `docgenTsconfig`

Type: `string`

The tsconfig that Storybook uses to read your component types for Controls and the Docs args table. The value is a path, absolute or relative to the config directory. Storybook uses it in place of the closest `tsconfig.json` for every file. A file that the tsconfig and its project references do not list joins its program, so it still gets docs, read with this tsconfig's compiler options. If Storybook cannot read the file, docgen reports an error instead of falling back to the closest `tsconfig.json`. For Vue, `@storybook/vue3-vite` sets this option from `framework.options.docgen.tsconfig` when you do not set it. For Angular, `@storybook/angular-vite` reads this option. Only server-side docgen (`features.docgenServer`, on by default) reads it. Builder docgen ignores it.

By default, Storybook builds a TypeScript program from the closest `tsconfig.json`, which often includes the whole app. Set this option to give docgen a smaller program, for example a tsconfig that includes only your components and their stories, or one that maps app modules to stub declarations with `paths`. A smaller program uses less time and memory.

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using, e.g. react-vite, nextjs, vue3-vite, etc.

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  typescript: {
    docgenTsconfig: '../tsconfig.docgen.json',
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
  typescript: {
    docgenTsconfig: '../tsconfig.docgen.json',
  },
};

export default config;
```

## `reactDocgen`

(⛔️ **Deprecated**)

Type: `'react-docgen' | 'react-docgen-typescript' | false`

Default:

- `false`: if `@storybook/react` is not installed
- `'react-docgen'`: if `@storybook/react` is installed and [`docgenServer`](https://storybook.js.org/docs/api/main-config/main-config-features.md#docgenserver) is off

Configures which library, if any, Storybook uses to parse React components on the legacy builder-based path: [react-docgen](https://github.com/reactjs/react-docgen) or [react-docgen-typescript](https://github.com/styleguidist/react-docgen-typescript). Set to `false` to disable parsing React components. `react-docgen-typescript` invokes the TypeScript compiler, which makes it slow but generally accurate. `react-docgen` performs its own analysis, which is much faster but incomplete.

Builder docgen is deprecated and will be removed in Storybook 12.
This option only applies when [`docgenServer`](https://storybook.js.org/docs/api/main-config/main-config-features.md#docgenserver) is off, and Storybook warns when it runs.
Storybook 11 enables server-side docgen by default.

Storybook does not install the libraries for builder docgen. See the Component documentation section of your framework, for example [React & Vite](https://storybook.js.org/docs/get-started/frameworks/react-vite.md#component-documentation), for the packages to install.

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    docgenServer: false,
  },
  typescript: {
    reactDocgen: 'react-docgen',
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
    docgenServer: false,
  },
  typescript: {
    reactDocgen: 'react-docgen',
  },
};

export default config;
```

## `reactDocgenTypescriptOptions`

(⛔️ **Deprecated**)

Type: `ReactDocgenTypescriptOptions`

Configures the options to pass to `react-docgen-typescript-plugin` if `react-docgen-typescript` is enabled and [`docgenServer`](https://storybook.js.org/docs/api/main-config/main-config-features.md#docgenserver) is off. See docs for available options [for Webpack projects](https://github.com/hipstersmoothie/react-docgen-typescript-plugin) or [for Vite projects](https://github.com/joshwooding/vite-plugin-react-docgen-typescript).

Server-side docgen does not translate these options.
Like [`reactDocgen`](#reactdocgen), this option is deprecated and will be removed in Storybook 12.

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  features: {
    docgenServer: false,
  },
  typescript: {
    reactDocgen: 'react-docgen-typescript',
    reactDocgenTypescriptOptions: {
      shouldExtractLiteralValuesFromEnum: true,
      // 👇 Default prop filter, which excludes props from node_modules
      propFilter: (prop) => (prop.parent ? !/node_modules/.test(prop.parent.fileName) : true),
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
  features: {
    docgenServer: false,
  },
  typescript: {
    reactDocgen: 'react-docgen-typescript',
    reactDocgenTypescriptOptions: {
      shouldExtractLiteralValuesFromEnum: true,
      // 👇 Default prop filter, which excludes props from node_modules
      propFilter: (prop) => (prop.parent ? !/node_modules/.test(prop.parent.fileName) : true),
    },
  },
};

export default config;
```

## `skipCompiler`

Type: `boolean`

Disable parsing of TypeScript files through the compiler, which is used for Webpack5.

```ts
// .storybook/main.ts — CSF 4
// Replace your-framework with the framework you are using (e.g., react-vite, nextjs, nextjs-vite)

export default defineMain({
  framework: '@storybook/your-framework',
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  typescript: {
    skipCompiler: true,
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
  typescript: {
    skipCompiler: true,
  },
};

export default config;
```
