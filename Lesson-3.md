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

We're going to use the Spoonacular Web API to search for recipes by ingredients. The API is free but you will need to [sign up for a key](https://spoonacular.com/food-api/console#Dashboard) before you can use it. 

Once you have your API key, the URL we'll be using is the API's [Random Recipes](https://spoonacular.com/food-api/docs#Get-Random-Recipes) endpoint. Note that the URL query string takes a `tags` parameter with a comma separated list of ingredients. We'll hard code in the URL that we want 8 results back and be sure to include your API key. Here's an example you can run in Postman (be sure to add in your own key)

```
https://api.spoonacular.com/recipes/random?tags=apples,sugar&number=8&apiKey=YOUR_API_KEY
```

Take a moment and play around with making requests and inspecting the response object that gets returned.

We're also going to use some npm packages to help us create our recipe application. Install the following packages and we'll take a look at what each one does

```bash
npm install primevue primeflex primeicons
```

### PrimeVue

[PrimeVue](https://primevue.org/) is a component library that offers us a rich set of Vue components out of the box that are well documented and easy to use. Check out the documentation to see all the components it has to offer. In our recipe app we're going to leverage the Chips, Fieldset, Button, Image, and Tag components.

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

[PrimeFlex](https://www.primefaces.org/primeflex/) is a CSS utility library. Utility libraries like this have grown in popularity over the last couple years. They are a collection of css classes that do single specific things like add margin, background color, positioning, etc. Any time you would otherwise find yourself writing a CSS property for an element, you can instead just add these classes as needed. There are a number of these utility libraries to choose from but we've chosen PrimeFlex because, as the name suggests, it's managed by the PrimeVue team and the two libraries compliment each other nicely. By using PrimeVue and PrimeFlex together we're only going to write **two** CSS rules in total while building our recipe app. Here is the first one. Add this single rule to your `main.css` file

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

The collapsable box on the left we'll call the `RecipeSearchForm` component and the box on the right we'll call `FavoriteRecipes`. The list of search results on the left we'll call `RecipeSearchResults` and the individual list items we'll call `RecipeListItem`. In your `components` directory, add a .vue file for each of those components and stub out empty script and template sections in each.

In `App.vue` import the RecipeSearchForm and the FavoriteRecipes components and add them to the template

> App.vue

```vue
<script setup>
import FavoriteRecipes from './components/FavoriteRecipes.vue'
import RecipeSearchForm from './components/RecipeSearchForm.vue'
</script>

<template>
  <div>
    <h1 class="text-center text-primary">Favorite Recipes</h1>
    <div class="app-container mx-auto">
      <main class="grid">
        <div class="col-12 md:col-6">
          <RecipeSearchForm />
        </div>
        <div class="col-12 md:col-6">
          <FavoriteRecipes />
        </div>
      </main>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 100rem;
}
</style>
```

Take a look at the PrimeFlex classes that we're using here to align and color the top header, and to put the top main components in a responsive grid. If you adjust your browser window you'll notice that they go from being in a row to vertically stacked on small screens

## Creating the SearchForm

Let's leverage the [Fieldset](https://primevue.org/fieldset/) component from PrimeVue. We can see from the documentation that it accepts a string prop named `legend` that will at the top label, and a prop named `toggleable` which will make it so we can expand and collapse the panel. 

```vue
<script setup>
import Fieldset from 'primevue/fieldset'
</script>

<template>
  <Fieldset legend="Search Recipes" :toggleable="true">
    <div>Search form goes here</div>
  </Fieldset>
</template>
```

If you open your browser you should now have an expansion panel that you can toggle up and down.

Next we're going to create a form and use the [Chips](https://primevue.org/chips/) component from PrimeVue. We'll create a `ref` to hold the array of strings for the ingredients and bind it to the Chips using `v-model`

> RecipeSearchForm.vue

```vue
<script setup>
import Button from 'primevue/button'
import Chips from 'primevue/chips'
import Fieldset from 'primevue/fieldset'
import { ref } from 'vue'

const ingredients = ref([])
</script>

<template>
  <Fieldset legend="Search Recipes" :toggleable="true">
    <form class="mt-4">
      <span class="p-float-label">
        <Chips id="chips" v-model="ingredients" class="block" />
        <label for="chips">Ingredients</label>
      </span>
      <div class="mt-4">
        <Button :disabled="!ingredients.length" type="submit">Search Recipes</Button>
      </div>
    </form>
  </Fieldset>
</template>
```

We should be successfully binding our `ingredients` ref to our Chips input element and disabling the Search button until at least one ingredient has been added. Now we need to figure out how to handle the submit event. 

If we were to follow the same sort of pattern we used in the last lesson, we might do something like this:

1. Declare a new ref variable called results. This would eventually hold the recipes we get back from spoonacular
2. Handle the `@submit` event from the form by making a request to the spoonacular API and setting `results.value` equal to the response
3. Pass the `results` down to the `RecipeSearchResults` components via props

But let's try something different. 

We're going to create something that front end developers commonly refer to as a **store**. The general idea behind a store is that we take state _out of the component tree_ and put it in a normal javascript file. This sounds like a small difference but the effect of this is that any component that needs access to this state--regardless of its position in the component tree--simply needs to `import` it. This frequently eliminates the need to pass props or emit events.

Let's create a new file that will act as our recipe store and we'll define our state inside there. Make a new folder under the `src` directory called `stores` and create a file called `useRecipeStore.js`. 

> **NOTE**: It's common practice to prefix these filenames with the word `use`

> useRecipeStore.js

```js
import { ref } from 'vue'

const apiKey = 'YOUR_API_KEY'
const spoonacularBaseUrl = `https://api.spoonacular.com/recipes/random?apiKey=${apiKey}`

const keywords = ref([])
const searchResults = ref([])
const isFetching = ref(false)

const search = async (ingredients) => {
  keywords.value = [...ingredients]
  isFetching.value = true

  const url = `${spoonacularBaseUrl}&number=8&tags=${ingredients.join(',')}`
  const res = await fetch(url)
  const data = await res.json()

  searchResults.value = data.recipes
  isFetching.value = false
}

export const useRecipeStore = () => {
  return {
    keywords,
    searchResults,
    isFetching,
    search
  }
}
```

Ok there's a lot to unpack here. First off, we're declaring 3 state variables--the `keywords` the user typed in, the `searchResults` that came back from the API, and an `isFetching` boolean that would be true during the brief moment we're waiting for an API response. Next we've defined a `search` function that accepts an array of ingredients as a parameter and makes the request to the spoonacular API. It also sets the `isFetching` state to `true` and then back to `false` after the response comes back. Lastly, we declare the only function that we're actually exporting from this file--`useRecipeStore`. If someone were to call this function, they'd get back an object that contains those 3 state variables along with the `search` function. 

> **NOTE** if you're using git, don't make a commit just yet. We want to avoid adding our API key to source control and we'll see later in the lesson how we can hide it.

Now go back to the `RecipeSearchForm` component so we can import and use the `useRecipeStore` function.

> RecipeSearchForm.vue

```vue
<script setup>
import Button from 'primevue/button'
import Chips from 'primevue/chips'
import Fieldset from 'primevue/fieldset'
import { ref } from 'vue'
import { useRecipeStore } from '../stores/useRecipeStore'

const { search } = useRecipeStore()

const ingredients = ref([])

const handleSubmit = () => {
  search(ingredients.value)
}
</script>
```

Now bind the new `handleSubmit` function to the form element's submit event

> RecipeSearchForm.vue

```vue
<form @submit.prevent="handleSubmit" class="mt-4">
```

When the form is submitted now, the component will call the `search` function that it imported from the store. The results that get returned from the API will then live in the store's state and not in the component's.

In the `RecipeSearchForm` template, add the `RecipeSearchResults` component below the form. (Don't forget to also import the component)

> RecipeSearchForm.vue

```vue
<div class="mt-6">
  <RecipeSearchResults />
</div>
```

## Accessing the store's state

While we might otherwise set up the `RecipeSearchResults` component to accept a `recipes` prop that needs to be passed in, we can now just import that state from the store. Update `RecipeSearchResults` component to the following

```vue
<script setup>
import { useRecipeStore } from '../stores/useRecipeStore'

const { searchResults, isFetching, keywords } = useRecipeStore()
</script>

<template>
  <div>
    isFetching:
    <pre>{{ isFetching }}</pre>
    keywords:
    <pre>{{ keywords }}</pre>
    Results:
    <pre>{{ searchResults }}</pre>
  </div>
</template>

<style scoped></style>
```

Try submitting the form to see the raw values dumped onto the screen.