![Vue Logo](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/banner.jpg)

[![](https://img.shields.io/badge/component-state_management-green?logo=vue.js)](https://vuejs.org/guide/scaling-up/state-management.html)

# State management

In this lesson we're going to build an app that lets users search for recipes by ingredients and save their favorites. While we make it we'll explore alternative ways of managing state in our application. 

> **Learning Objectives**: By the end of this chapter you should know how to
>
> - Define what a store is
> - Discuss the differences between using a store and using props/emits to manage state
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

Let's create a new file that will act as our recipe store and we'll define our state inside there. Make a new folder under the `src` directory called `stores` and create a file called `recipeStore.js`. 

> recipeStore.js

```js
import { ref } from 'vue'

const apiKey = '579e462937de40cfab3e21b90a4106f4'
const spoonacularBaseUrl = `https://api.spoonacular.com/recipes/random?apiKey=${apiKey}`

export const keywords = ref([])
export const searchResults = ref([])
export const isFetching = ref(false)

export const search = async (ingredients) => {
  keywords.value = [...ingredients]
  isFetching.value = true

  const url = `${spoonacularBaseUrl}&number=8&tags=${ingredients.join(',')}`
  const res = await fetch(url)
  const data = await res.json()

  searchResults.value = data.recipes
  isFetching.value = false
}
```

Let's unpack all this. First off, we're declaring 3 state variables--the `keywords` the user typed in, the `searchResults` that came back from the API, and an `isFetching` boolean that would be true during the brief moment we're waiting for an API response. And next we've defined a `search` function that accepts an array of ingredients as a parameter and makes the request to the spoonacular API. It also sets the `isFetching` state to `true` and then back to `false` after the response comes back.

> **NOTE** if you're using git, don't make a commit just yet. We want to avoid adding our API key to source control and we'll see later in the lesson how we can hide it.

Now go back to the `RecipeSearchForm` component so we can import and use the `search` function from the store.

> RecipeSearchForm.vue

```vue
<script setup>
import Button from 'primevue/button'
import Chips from 'primevue/chips'
import Fieldset from 'primevue/fieldset'
import { ref } from 'vue'
import { search } from '../stores/recipeStore'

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
import { searchResults, isFetching, keywords } from '../stores/recipeStore'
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

## Adding a loading indicator

Let's add a PrimeVue [ProgressSpinner](https://primevue.org/progressspinner/) to the results component to let the user know that the results are being loaded. We'll conditionally show the spinner if `isFetching` is true. If `isFetching` is false we can show a message showing something like "Found {n} recipes using {ingredients}". Inside `RecipeSearchResults` import the ProgressSpinner from  PrimeVue and add the following code to the template

```js
import ProgressSpinner from 'primevue/progressspinner'
```

```vue
<template>
  <div>
    <div v-if="keywords.length">
      <div v-if="isFetching">
        <h5 class="text-center">Searching for recipes...</h5>
        <div class="flex justify-content-center">
          <ProgressSpinner />
        </div>
      </div>
      <div v-else>
        Found {{ searchResults.length }} recipe(s) using
        <strong class="text-color-secondary">{{ keywords.join(', ') }}</strong>
      </div>
    </div>
    <p v-else>Add ingredients to find recipes</p>
  </div>
</template>
```

After submitting the form now you should see the spinner while we're waiting for a response from the API, followed by a message saying the number of results that were returned.

## Creating the RecipeListItem component

We're now ready to implement the individual `RecipeListItem` component. This component doesn't need to know about the loading state or even the state of the whole list of recipes. It really only needs to know about a single recipe. For this reason, we're not going to have it import from the store. Instead we'll have it accept props for the things that it needs. If you look at the demo application you'll notice that it shows the following things for each recipe:

- An image
- The title
- A list of categories
- The time it takes to make
- How many servings it makes
- A link to see the full recipe

We're going to make our `RecipeListItem` component accept a prop for each of these items. We're also going to make a prop for the recipe's ID so we can save it. Update the script section of `RecipeListItem` to the following

```vue
<script setup>
const props = defineProps([
  'recipeId',
  'imageUrl',
  'title',
  'categories',
  'minutes',
  'servings',
  'url'
])
</script>
```

Now back in the `RecipeSearchResults` component, we're going to iterate over the recipes in our `searchResults` array and render a `RecipeListItem` for each one while passing all the required props. (Don't forget to import the 

> RecipeSearchResults.vue

```vue
<div v-for="recipe in searchResults" :key="recipe.id" class="mt-3">
  <RecipeListItem
    :recipe-id="recipe.id"
    :image-url="recipe.image"
    :title="recipe.title"
    :categories="recipe.dishTypes"
    :minutes="recipe.readyInMinutes"
    :servings="recipe.servings"
    :url="recipe.sourceUrl"
  />
</div>
```

> **NOTE**: Notice that the props we declare in our component use _camelCasing_ while in the templates we can reference them using _kebab-casing_. This becomes evident in props that are more than one word. The props `recipeId` and `imageUrl` that we defined previously can be using in the template like `recipe-id` and `image-url`. This is just a nice thing that Vue templates allows us to do since camelCase is standard in Javascript but kebab-case is typically used in HTML.

Test this out in your browser by running a search. We haven't added much to our list item's template yet so there's not much to look at, but we can open up the Vue Devtools to see that all the props have been passed down correctly.

Now let's render all the recipe information in a nice way. We'll use the [Image](https://primevue.org/image/) and [Tag](https://primevue.org/tag/) components to help us. Import those two components and add the following to the template

> RecipeListItem.vue

```js
import Image from 'primevue/image'
import Tag from 'primevue/tag'
```

```vue
<template>
  <div class="flex py-2">
    <Image :src="props.imageUrl" width="180" preview />
    <div class="flex-grow-1 pl-3">
      <div>
        <h3 class="text-primary mt-0 mb-1">{{ props.title }}</h3>
        <Tag
          v-for="category in categories"
          :key="category"
          :value="category"
          rounded
          class="mr-1 mb-1 surface-300 py-0"
        />
        <p class="text-secondary-600 text-xs my-1">
          <i class="pi pi-clock mr-1"></i>
          {{ props.minutes }} minutes
        </p>
        <p class="text-secondary-600 text-xs my-1">
          <i class="pi pi-users mr-1"></i>
          Serves {{ props.servings }}
        </p>
        <a :href="props.url" class="text-sm" target="_blank">View recipe</a>
      </div>
    </div>
  </div>
</template>
```

We're again using a nice combination of prebuilt PrimeVue components and PrimeFlex css classes to help with spacing and coloring. This is also our first look at using PrimeIcons which are used just by adding css classes to `<i>` tags

```html
<i class="pi pi-clock mr-1"></i>
```

## Creating a favorites store

Users should be able to flag recipes as one of their favorites. This array of recipes is another piece of state that we need to manage. Let's create another store to hold it in. Inside the `stores` directory, create file called `favoritesStore.js` and add the following code

```js
import { ref } from 'vue'

export const favorites = ref([])

export const addToFavorites = (recipe) => {
  favorites.value = [...favorites.value, recipe]
}

export const removeFavorite = (id) => {
  favorites.value = favorites.value.filter((r) => r.recipeId !== id)
}
```

## Adding favorites using the store

Update the template in the `RecipeListItem` component to put a star icon to the right side of the recipe's title.

```vue
<template>
  <div class="flex py-2">
    <Image :src="props.imageUrl" width="180" preview />
    <div class="flex-grow-1 pl-3">
      <div>
        <div class="flex">
          <h3 class="text-primary mt-0 mb-1">{{ props.title }}</h3>
          <i class="pi pi-star ml-auto text-yellow-400 text-xl"></i>
        </div>
        <Tag
          v-for="category in categories"
          :key="category"
          :value="category"
          rounded
          class="mr-1 mb-1 surface-300 py-0"
        />
        <p class="text-secondary-600 text-xs my-1">
          <i class="pi pi-clock mr-1"></i>
          {{ props.minutes }} minutes
        </p>
        <p class="text-secondary-600 text-xs my-1">
          <i class="pi pi-users mr-1"></i>
          Serves {{ props.servings }}
        </p>
        <a :href="props.url" class="text-sm" target="_blank">View recipe</a>
      </div>
    </div>
  </div>
</template>
```

We're going to need to add a click handler to that new icon. We the user clicks it, the recipe should be added to the array of favorite recipes, and the star should visibly change from being just an outline to being filled in to indicate it is already flagged as a favorite. Clicking the star again should toggle its favorite status back off. 

We're going to use a few Vue features to do this. This will be the order: 

- First we're going to import everything from the favorites store (the `favorites` array, the `addToFavorites` function, and the `removeFavorite` function)
- We're going to add a computed value inside the component called `isFavorite` that will check if the recipe is already in the list of facorites
- We're going to add a class binding to the icon so that if the recipe is favorited, the icon we'll use is `pi-star-filled`. Otherwise it will be `pi-star` (which is just the star outline)
- Finally we'll add a click handler to the star icon and call a function that toggles whether or not it's a favorite


Start by importing everything from the `favoriteStore`

> RecipeListItem.vue

```js
import { favorites, addToFavorites, removeFavorite } from '../stores/favoritesStore'
```

Now add the `computed` value inside the script section. (Don't forget to import the `computed` function from vue). This is going to check if any of the recipes in the `favorites` have an ID that matches the one we have from props.

```js
const isFavorite = computed(() => {
  return favorites.value.some((favorite) => favorite.recipeId === props.recipeId)
})
```

Now, using class binding, conditionally set which class goes on the star icon. If `isFavorite` is true, the `<i>` tag should have a class of `pi-star-fill` otherwise it should just be `pi-star` 

```vue
<i 
  :class="{ 'pi-star': !isFavorite, 'pi-star-fill': isFavorite }" 
  class="pi ml-auto text-yellow-400 text-xl"
>
```

Now create a `toggleFavorite` function that either calls `removeFavorite` or `addToFavorites` depending on if the recipe is already a favorite

```js
const toggleFavorite = () => {
  if (isFavorite.value) {
    removeFavorite(props.recipeId)
  } else {
    const recipe = {
      recipeId: props.recipeId,
      imageUrl: props.imageUrl,
      title: props.title,
      categories: props.categories,
      minutes: props.minutes,
      servings: props.servings,
      url: props.url
    }
    addToFavorites(recipe)
  }
}
```

Finally, add a click handler to the icon and call the `toggleFavorites` function

```vue
<i
  @click="toggleFavorite"
  :class="{ 'pi-star': !isFavorite, 'pi-star-fill': isFavorite }"
  class="pi ml-auto text-yellow-400 text-xl"
>
```

If everything is wired up correctly, you should now be able to toggle favorite recipes on and off by clicking the star icon. You can also inspect any of the `RecipeListItem` components in the Vue Devtools to see that the `favorites` array is updating as you toggle the recipes.

## Showing a list of favorites

This step is now actually incredibly simple. The only thing we need the `FavoriteRecipes` component to do is import `favorites` from the `favoritesStore` and render a `RecipleListItem` inside a `v-for` loop. 

```vue
<script setup>
import Fieldset from 'primevue/fieldset'
import { favorites } from '../stores/favoritesStore'
import RecipeListItem from './RecipeListItem.vue'
</script>

<template>
  <Fieldset legend="Favorite Recipes" toggleable>
    <RecipeListItem
      v-for="recipe in favorites"
      :key="recipe.recipeId"
      :recipe-id="recipe.recipeId"
      :image-url="recipe.imageUrl"
      :title="recipe.title"
      :url="recipe.url"
      :categories="recipe.categories"
      :minutes="recipe.minutes"
      :servings="recipe.servings"
    />
  </Fieldset>
</template>
```

This is where we can really see the benefits of using the store to manage our state. Remember that the two components that care about the `favorites` state are `RecipeListItem` and `FavoriteRecipes`. If you open up Vue Devtools and take a look at the component tree, you can see how far apart these two components are. If we didn't use a store, and instead relied on `props` and `emits`, we likely would have needed to declare the `favorites` state inside the `App.vue` component, and clicking the favorite toggle icon from the search results would have needed to emit _multiple_ levels up just so it could be passed back down as props to the `FavoriteRecipes` component. This just saved us a ton of time!

The process of passing the same props down multiple levels of components (or emitting the same events up multiple levels) is commonly referred to as **prop drilling**. It's a painful process, and we can start to see how these stores can give us an alternative.

## So should we just always use stores?

Stores seem pretty great, right? So should we always use them to manage our state? 

No. Actually most of the time you should probably just be relying on managing state using props and emits. Think of stores as representing **global** state, or put another way, state that would follow a user around throughout the whole application. It's hard to tell the difference on our application today since it's so small and only has one screen, but on larger applications here are some examples of global state

- user state (is the user logged in and what permissions/roles do they have)
- theme preferences (if your application has light and dark modes, what did the user set as their preference)
- shopping cart (if your application sells products, the user should be able to navigate to many different product pages and add to their cart)

## Protecting API Keys

We don't want to include our spoonacular API key in our git repo. Vite gives us a convenient way to hide it. In the root of your project, create a file called `.env.local` (notice the leading `.`). This file by default will be ignored by git. Copy your API key that's currently in the `recipeStore.js` file and place it in the `.env.local` file like this. **NOTE**: don't add any quotes around your key.

```
VITE_APP_API_KEY=your_key_goes_here
```

We've just created a new environment variable called `VITE_APP_API_KEY`. We can now use this variable anywhere in our application like this

```
const apiKey = import.meta.env.VITE_APP_API_KEY
```

Take a moment and replace the line in your `recipeStore.js` file to use this variable instead of the actual key. 

You're now free to check this code into Github.

## Final Touches

We're still not at the point where we have a good persistence layer, but we can still add our saved recipes inside local storage so that it will survive a refresh.

Inside `favoritesStore.js` We'll make a function called `saveFavorites` and we'll call it from inside the `addToFavorites` and `removeFavorite` functions 

```js
const saveRecipes = () => {
  localStorage.setItem('recipes', JSON.stringify(favorites.value))
}

```js
const saveFavorites = () => {
  localStorage.setItem('recipes', JSON.stringify(favorites.value))
}

export const addToFavorites = (recipe) => {
  favorites.value = [...favorites.value, recipe]
  saveFavorites()
}

export const removeFavorite = (id) => {
  favorites.value = favorites.value.filter((r) => r.recipeId !== id)
  saveFavorites()
}
```

If you go back to your browser and inspect local storage in your DevTools you'll notice that the array of favorites gets updated each time you toggle the favorite button. But if you refresh the page, the list still isn't pre-populating. To do this, all we need to do is read from local storage when we first initialize the `favorites` array.

> favoritesStore.js

```js
const localStorageFavorites = JSON.parse(localStorage.getItem('recipes'))

export const favorites = ref(localStorageFavorites || [])
```