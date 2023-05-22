![Vue Logo](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/banner.jpg)

[![](https://img.shields.io/badge/component-composables-green?logo=vue.js)](https://vuejs.org/guide/essentials/list.html)
[![](https://img.shields.io/badge/component-state_management-green?logo=vue.js)](https://vuejs.org/guide/scaling-up/state-management.html)

# State management

In this lesson we're going to build an app that lets users search for recipes by ingredients and save their favorites. While we make it we'll explore alternative ways of managing state in our application. 

> **Learning Objectives**: By the end of this chapter you should know how to
>
> - Define what a store is
> - Leverage the Composition API to create state that's shared among multiple components
> - Recognize the pros and cons of putting application state in a store

You'll notice that the application we're building in this lesson is pretty similar to our phonebook application we created in the previous lesson. The intention of this lesson is to take the same sort of project, and explore alternative ways we can manage state in an application. 

## What is state management

Modern front end applications handle lots of state, and frequently that state needs to be shared among multiple components while staying in sync. This can be a difficult task sometimes. Especially as the features in our applications grow.

We saw in the last lesson how we can effectively move data around a component tree. We can define state variables in any component using the `ref` function and when needed, we can pass data down the component tree through props, or pass data up to the parent component via emitting events. Most of the time this pattern works great, but today we're going to make a similar app and use alternative approach to state management. Afterwards we'll discuss when is an appropriate time to use one strategy over the other. 

## Project setup

Creating the project will be the same as our previous application.

`cd` into the directory you'd like to create your application and run

```sh
npm create vue@3
```

Answer the prompts with the following responses

|           Prompt           |     Answer           |
| :------------------------: | :------------------: |
| Project Name           | recipes   |
| Add Typescript         | No        |
| Add JSX Support        | No        |
| Add Vue Router         | No        |
| Add Pinia              | No        |
| Add Vitest             | No        |
| Add End to End Testing | No        |
| Add ESLint             | Yes       |
| Add Prettier           | Yes       |

We'll once again want to remove the boiler plate code. Do the following to get our app in a clean state:

- Delete all files under the `components` directory (don't delete the folder itself)
- With the exception of `main.css`, delete all the other files in the `assets` directory
- Delete all the code inside `main.css`
- Delete the code inside `App.vue` and leave only empty `script` `template` and `style` sections

## External tools

