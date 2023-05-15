![Vue Logo](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/banner.jpg)

[![](https://img.shields.io/badge/component-ref-green?logo=vue.js)](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#reactive-variables-with-ref)
[![](https://img.shields.io/badge/component-text_interpolation-green?logo=vue.js)](https://vuejs.org/guide/essentials/template-syntax.html#text-interpolation)
[![](https://img.shields.io/badge/component-v--for-green?logo=vue.js)](https://vuejs.org/guide/essentials/list.html)
[![](https://img.shields.io/badge/component-props-green?logo=vue.js)](https://vuejs.org/guide/components/props.html#props)
[![](https://img.shields.io/badge/component-class_binding-green?logo=vue.js)](https://vuejs.org/guide/essentials/class-and-style.html#class-and-style-bindings)
[![](https://img.shields.io/badge/component-emit_custom_events-green?logo=vue.js)](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits)
[![](https://img.shields.io/badge/component-computed_properties-green?logo=vue.js)](https://vuejs.org/guide/essentials/computed.html)

# Making a simple Todo app

In this lesson we're going to use multiple components to make a simple Todo application.

> **Learning Objectives**: By the end of this chapter you should know how to
>
> - Create a new Vue application
> - Use multiple components together
> - Render lists using `v-for`
> - Pass data to child components via `props`
> - emit custom events to parent components
> - Use class binding to conditionally add CSS to an HTML element
> - Define computed properties on a component

## Creating a new Vue app

`cd` into the directory you'd like to create your application and run

```sh
npm create vue@3
```

This will take you through the project setup and prompt you for a couple settings. Answer with the following responses

|           prompt           |     answer           |
| :------------------------: | :------------------: |
|     Project Name           | todo |
|      Add Typescript        | No   |
|       Add JSX Support      | No   |
|    Add Vue Router          | No   |
| Add Pinia                  | No   |
|       Add Vitest           | No   |
|     Add End to End Testing | No   |
|       Add ESLint           | Yes  |
|       Add Prettier         | Yes  |
