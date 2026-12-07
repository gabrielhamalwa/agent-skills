# Using Storybook with AI

Storybook helps your coding agent build UI that fits your project: it reuses your components, writes and tests stories, and gives you a review of its work. These AI features aren't available for your framework yet. See [supported frameworks](https://storybook.js.org/docs/ai/connect.md#supported-frameworks).

Storybook helps your coding agent build UI that fits your project. Your agent reuses the components you already have, writes stories for what it builds, knows how to test them, and can show you a review to check the result.

## What your agent can do

- [**Set up Storybook**](https://storybook.js.org/docs/ai/skills/setup.md): configure Storybook for your project and write the first stories.
- [**Change UI**](https://storybook.js.org/docs/ai/agents-md.md): look up existing components, write or update stories for each change, know how to run the story tests with accessibility checks, and offer a review.
- [**Answer questions about components**](https://storybook.js.org/docs/ai/skills/component-docs.md): choose the right component and use only the props it documents.
- [**Show you its work**](https://storybook.js.org/docs/ai/skills/ui-review.md): a review groups the stories that a change affects, so you can check them in one place.

## How it works

Storybook gives your agent _skills_: short instruction files in your repository that tell the agent what to do and when. Each skill gets its full instructions from your installed Storybook. The instructions match your framework, renderer, and Storybook version, so they stay correct when you upgrade.

A [section in your project's `AGENTS.md`](https://storybook.js.org/docs/ai/agents-md.md) tells your agent which skills to use and how to run the story tests for a UI change. You can edit or remove it.

Projects that prefer using MCP tools instead of skills can connect to the [Storybook MCP server](https://storybook.js.org/docs/ai/reference/mcp-server.md) instead.

## Get started

1. [Connect your agent](https://storybook.js.org/docs/ai/connect.md) to Storybook.
2. If your project doesn't have stories yet, have your agent [set up Storybook](https://storybook.js.org/docs/ai/skills/setup.md).
3. Ask your agent to build some UI. It follows the [Storybook section in `AGENTS.md`](https://storybook.js.org/docs/ai/agents-md.md) and ends with a line that offers a [review](https://storybook.js.org/docs/ai/skills/ui-review.md). Ask for it to see the changed components in Storybook.

To get the best results, follow the [best practices](https://storybook.js.org/docs/ai/best-practices.md) for documenting your components.

**More AI resources**

- [Connect your agent](https://storybook.js.org/docs/ai/connect.md)
- [Setup](https://storybook.js.org/docs/ai/skills/setup.md)
- [The AGENTS.md section](https://storybook.js.org/docs/ai/agents-md.md)
- [Component docs](https://storybook.js.org/docs/ai/skills/component-docs.md)
- [Write stories](https://storybook.js.org/docs/ai/skills/write-stories.md)
- [Test stories](https://storybook.js.org/docs/ai/skills/test-stories.md)
- [UI review](https://storybook.js.org/docs/ai/skills/ui-review.md)
- [Use a published Storybook](https://storybook.js.org/docs/ai/published-storybook.md)
- [Best practices for using Storybook with AI](https://storybook.js.org/docs/ai/best-practices.md)
- [Manifests](https://storybook.js.org/docs/ai/reference/manifests.md)
- [MCP server](https://storybook.js.org/docs/ai/reference/mcp-server.md)
