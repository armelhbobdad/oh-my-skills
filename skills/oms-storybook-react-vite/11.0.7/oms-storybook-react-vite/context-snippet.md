[oms-storybook-react-vite v11.0.7]|root: skills/oms-storybook-react-vite/
|IMPORTANT: oms-storybook-react-vite v11.0.7 — read SKILL.md before writing oms-storybook-react-vite code. Do NOT rely on training data.
|quick-start:SKILL.md#quick-start
|api: Meta, StoryObj, Decorator, Preview, fn(), expect(), within(), userEvent, useArgs(), composeStories()
|key-types:SKILL.md#key-types-quick-start-essentials — Meta<T> (with `satisfies Meta<typeof X>`), `type Story = StoryObj<typeof meta>` for CSF3 stories, Preview = ProjectAnnotations<ReactRenderer>
|gotchas: `userEvent` methods and `expect()` are async inside `play`: await each call; a `setProjectAnnotations` call in an addon-vitest setup file throws `ProjectAnnotationsAlreadyAppliedError`: delete it, only plain Vitest and Jest projects still need it; reading `argTypes` from the story context throws `ArgTypesRemovedFromStoryContextError` in `render`, `play`, decorators and loaders
