![Vue Logo](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/banner.jpg)

[![](https://img.shields.io/badge/component-composables-green?logo=vue.js)](https://vuejs.org/guide/essentials/list.html)
[![](https://img.shields.io/badge/component-state_management-green?logo=vue.js)](https://vuejs.org/guide/scaling-up/state-management.html)

# State management

In this lesson we're going to build an app that lets users search for recipes by ingredients and save their favorites. While we make it we'll explore alternative ways of managing state in our application. 

> **Learning Objectives**: By the end of this chapter you should know how to
>
> - Define what a store is
> - Define what a composable is and list it's benefits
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

We're going to use some 3rd part tools to help us create our recipe application. Install the following npm packages and we'll take a look at what each one does

```bash
npm install primevue primeflex primeicons
```

### PrimeVue

[PrimeVue](https://primevue.org/) is a component library that offers us a rich set of Vue components out of the box that are well documented and easy to use. Check out the documentation to see all the components it has to offer. In our recipe app we're going to leverage the Chips, Fieldset, Image, and Tag components.

To use the library we just have to make a couple small updates to our `main.js` file.

> main.js

```js
import PrimeVue from 'primevue/config'
import 'primevue/resources/primevue.min.css'
import 'primevue/resources/themes/arya-green/theme.css'
import './assets/main.css'

import { createApp } from 'vue'
import App from './App.vue'

createApp(App).use(PrimeVue).mount('#app')
```

> **NOTE:** PrimeVue has an excellent selection of pre-built themes and swapping them out is incredibly simple. To see the full list available check out their [theming documentation](https://primevue.org/theming/). I've chosen **arya-green** theme for this application, but you're welcome to use any of the others listed. The only thing you'll need to change in your code is that last `import` statement inside `main.js`

### PrimeFlex

[PrimeFlex](https://www.primefaces.org/primeflex/) is a CSS utility library. Utility libraries like this have grown in popularity over the last couple years. They are a collection of css classes that do single specific things like add margin, background color, positioning, etc. Any time you would otherwise find yourself writing a CSS property for an element, you can instead just add these classes as needed. There are a number of these utility libraries to choose from but we've chosen PrimeFlex because, as the name suggests, it's managed by the PrimeVue team and the two libraries compliment each other nicely. By using PrimeVue and PrimeFlex together we're only going to write a single line of CSS while building our recipe app. Add this single rule to your `main.css` file

```css
body {
  font-family: var(--font-family);
}
```

And now import the PrimeFlex library at the top of your `main.js` file

```js
import 'primeflex/primeflex.css'
```

### PrimeIcons

[PrimeIcons](https://primevue.org/icons) is a small icon library that can be used with PrimeVue. Add this final `import` statement to your `main.js` file

```js
import 'primeicons/primeicons.css'
```


## Stubbing out our components

Let's take a look at the demo application again and start to plan out what components we'll want to create. We can change our minds later but I find it helpful to stub out the larger components I think I'll need.

The collapsable box on the left we'll call the `RecipeSearchForm` component and the box on the right we'll call `FavoriteRecipes`. The list of search results on the left we'll call `RecipeSearchResults` and the individual list items we'll call `RecipeListItem`. In your `components` directory, add a .vue file for each of those components and stub out empty script and template sections in each. (You can stub out a style section if you like too, although we won't be needing it in this lesson since we're not writing any CSS)
