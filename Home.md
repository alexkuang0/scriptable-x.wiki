## Native components

- ListWidget: `<widget>`
- WidgetStack: `<stack>`
- WidgetText: `<text>`
- WidgetImage: `<image>`
- WidgetDate: `<date>`
- WidgetSpacer: `<spacer>`

## Custom components

- Per JSX transpiling convention, custom component name must have first letter capitalized.
- Only functional components are supported in ScriptableX.

```jsx
function Hello({ name }) {
  return <text>Hello, { name }</text>
}

render(<Hello />)
```
