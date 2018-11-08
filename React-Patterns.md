# React/TypeScript/JSX Pattern Library

Prettier and ESLint provide static analysis as part of the build process. This guide is designed to provide answers to the age-old question _“how did we do that last time again?”_

1. [Basic Rules](#basic-rules)
2. [Naming](#naming)
3. [General Syntax](#general-syntax)
4. [Common Patterns](#common-patterns)
5. [Emotion](#emotion)
6. [Formik](#formik)


## Basic Rules

* Only one React component per file.
* If you are using a pattern from this guide, it’s helpful to include a link back to it in a comment.

## Naming

* File name should match the component name.
* Use `.tsx` extension for React components.

## General syntax

* Prefer `<></>` shorthand over `<React.Fragment></React.Fragment>`.
* 

## Common Patterns

1. [Specifying defaultProps](#specifying-defaultprops)


### Specifying defaultProps

Declare as a field on the component’s Class definition, and set its type as a Partial of the component’s Props interface.

```tsx
static defaultProps: Partial<Props> = {
    prop: 'value',
};
```

## Emotion

* Styling should be declared as a `css()` object variable, and passed in as the element’s `className`.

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