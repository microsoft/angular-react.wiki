Wrapper library for [`office-ui-fabric-react`](https://github.com/OfficeDev/office-ui-fabric-react), exposed as `@angular-react/fabric` and actively maintained and [published on npm](https://www.npmjs.com/package/@angular-react/fabric).

Contains quite a good coverage as far as wrapping the React components go, and for the wrapped components allows passing in all props as `Input`s, listening to all events via `Output`s, as well as pass in render props where applicable (see more details in [ReactWrapperComponent](./Wrapper-libraries:-ReactWrapperComponent.md#Render-props)).

In addition, some components have alternative declarative syntax for things that would make more sense as such in Angular-world, like `<fab-command-bar>` allowing using it's items in a declarative manner, via `<fab-command-bar-item>`. These make authoring apps much simpler in a lot of cases, leveraging Angular's data-binding to it's full extend, instead of changing things imperatively. These should be added when it makes sense and makes using the wrapper components easier, though it does introduce more complexity.

## Docs & Guidelines

- We try to stick to the official [`office-ui-fabric-react`](https://developer.microsoft.com/en-us/fabric/#/components) naming whenever possible, with a few minor changes to fit the Angular conventions:
	- Any React component (PascalCase-d) is changed to kebab-case, and prefixed with `fab-`. e.g. `MessageBar` -> `fab-message-bar`, `Checkbox` -> `fab-checkbox`.
	- For any documentation needs - check out the official ones for the React component, and convert the naming according to the above, as needed. Render props are "translated" [as described here](https://github.com/Microsoft/angular-react/wiki/Wrapper-libraries%3A-ReactWrapperComponent#render-props).

- When `office-ui-fabric-react` marks a prop as deprecated, we remove it the next time around we upgrade our dependency on it. We're more harsh with deprecation since the wrapper components are currently authored & maintained completely manually (see [#91](https://github.com/Microsoft/angular-react/issues/91)), and maintaining more props means more manual work.
