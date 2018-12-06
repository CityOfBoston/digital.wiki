# React/TypeScript/JSX Pattern Library

Prettier and ESLint provide static analysis as part of the build process. This guide is intended to provide answers to the age-old question _“how did we do that last time again?”_

1. [Basic Rules](#basic-rules)
2. [Naming](#naming)
3. [General Syntax](#general-syntax)
4. [Common Patterns](#common-patterns)
5. [Emotion](#emotion)
6. [Formik](#formik)


## Basic Rules
* Only one React component per file.
* If you are using a pattern from this guide, it may be helpful to include a link back to it in a comment.

## Naming
* File name should match the component name.
* Use `.tsx` extension for React components.
* Interface and type names should be in PascalCase.

## General syntax
* Prefer `<></>` shorthand over `<React.Fragment></React.Fragment>`.
* Avoid `var`; use `const` by default, or `let` when necessary.

## Common Patterns
1. [Specifying defaultProps](#specifying-defaultprops)
2. [Using Refs](#using-refs)
3. [Overriding TSC type errors](#overriding-type-errors)


### Specifying defaultProps
Declare as a field on the component’s Class definition, and set its type as a Partial of the component’s Props interface.

```tsx
interface Props {
  isReady: boolean;
  firstName?: string;
}

static defaultProps: Partial<Props> = {
  isReady: false,
};
```

### Using Refs
See https://reactjs.org/docs/refs-and-the-dom.html for detailed information. When referencing a Ref in your code, don’t forget that you need to use the `current` attribute to access the actual DOM element!

```tsx
export default class CustomInput extends React.Component {
  private inputRef: any = React.createRef<HTMLInputElement>();
  
  private logValue = (): void => {
    console.log(this.inputRef.current.value);
  }

  render() {
    return (
      <input type="text" ref={this.inputRef} />
    );
  }
}
```


### Overriding Type Errors
Remember: TypeScript errors are for **our** benefit as developers, so we should always take the time to resolve type errors as often as possible. Override only as a last resort!

```tsx
//@ts-ignore
this.setState({ [event.target.name]: event.target.value }); // avoid

this.setState({ [event.target.name]: event.target.value } as any); // preferred
```



## Emotion
* Styling should be declared as a `css()` object variable, and passed in as the element’s `className`.
* Use ALL_CAPS when naming these variables.

```jsx
const COMPONENT_STYLING = css({
  fontSize: '17px',
  '& a': {
    display: 'block',
    width: 20,
    overflow: 'hidden',
  },
});
```