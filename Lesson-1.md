![Vue Logo](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/banner.jpg)

[![](https://img.shields.io/badge/component-ref-green?logo=vue.js)](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#reactive-variables-with-ref)
[![](https://img.shields.io/badge/component-text_interpolation-green?logo=vue.js)](https://vuejs.org/guide/essentials/template-syntax.html#text-interpolation)
[![](https://img.shields.io/badge/component-v--if-green?logo=vue.js)](https://vuejs.org/guide/essentials/conditional.html)
[![](https://img.shields.io/badge/component-attribute_binding-green?logo=vue.js)](https://vuejs.org/guide/essentials/template-syntax.html#attribute-bindings)

# Getting Started

> **Learning Objectives**: By the end of this chapter you should know how to
>
> - Create a single file component and identify the parts
> - Declare a reactive state variable in a component using `ref`
> - Dynamically render text in a template
> - Define a function in component and call it from the template
> - Conditionally render parts of your template
> - Dynamically bind to HTML attributes

Let's start out by playing with some of the Vue syntax inside [this sandbox](https://play.vuejs.org/). Get rid of the boiler plate code in the editor and replace it with the following

```vue
<script setup>
</script>

<template>
  <h1>Hello World</h1>
</template>

<style scoped>
</style>
```

This is our first look at the structure of a Vue component. This is an example of what Vue calls a **Single File Component (SFC)**. The beauty here is that while the component is contained within a single file, we have separated our concerns between the functionality, markup, and styling. The individual parts consist of:

- _**script (setup)**_ - Where we define the state and behavior of our component. In this course we'll be using JavaScript but the script section also supports TypeScript
- _**template**_ - Where we define the html content of our component
- _**style**_ - Where we define the styling of our components. Note the presence of the `scoped` attribute in this tag. With this attribute included, the styles we define here will only affect this component. By default, styling is done in CSS, however the style section also can support SCSS, LESS, or Stylus

We currently just have a hardcoded "Hello World" in our template, but let's start to make this a little more dynamic. Let's declare a state variable in our script section and render it in our template

## Declaring State

To declare state variable in our component we use a function we get from Vue called `ref`. We'll import the function in our `script` section and use it like this

```vue
<script setup>
import { ref } from 'vue'
  
const greeting = ref('Hello Vue Developer!')
</script>
```

## Template Syntax: Text Interpolation

Any variables that we create inside our `script` section are available to use inside the `template`. Now that we have this `greeting` variable, let's render it. We can do that in our template by wrapping it in a set of double curly braces like this

```vue
<template>
  <h1>{{ greeting }}</h1>
</template>
```

This is called _**text interpolation**_--we're using a variable from our `script` to render dynamic text in our component.

## Updating State

The nature of "state" is that it can change over time. Just like state in React, our variables that we created with `ref` are _reactive_. What that means is if the value of `greeting` were to change, the text inside our `<h1>` would also change. Let's test this out by doing the following

1. Create a simple function that changes `greeting` to something else
1. Add a button to the template and call the function when it's clicked

### Adding the function
Add this function to the script section

```vue
<script setup>
import { ref } from 'vue'
  
const greeting = ref('Hello Vue Developer!')
  
const increaseExcitement = () => {
  greeting.value += '!'
}
</script>
```

We now have a function called `increaseExcitement` that appends an exclamation mark to the end of greeting. Notice though the use of `.value` here on `greeting`. Until you get used to this, you'll be tempted to incorrectly write this

```js
// This won't work!
const increaseExcitement = () => {
  greeting += '!'
}
```

When we access the value of variables that we create with the `ref` function, we have to use `.value`

But wait... you might be thinking "why didn't we use `greeting.value` inside our template's `<h1>` tag?". Well, you actually _don't_ need to. Vue does this "unwrapping" for you automatically in the template. So the takeaway is this: use `.value` on ref variables inside your `script` but don't use it inside the `template`. I'll admit it takes some getting used to, but it is one of the very few "gotchas" in Vue

### Binding the function to a button click

Now that we've got a function that'll update `greeting`, let's call it when a user clicks a button. Add a button to the template

```vue
<template>
  <h1>{{ greeting }}</h1>
  <button>
    More Excitement
  </button>
</template>
```

We now have a button. The next step is to bind the click event to our function. The way we bind to events in Vue is by using the `@` symbol followed by the type of the event

```vue
<template>
  <h1>{{ greeting }}</h1>
  <button @click="increaseExcitement">
    More Excitement
  </button>
</template>
```

Here we're binding the button's click event to the `increaseExcitement` function. Any time the button is clicked the function will be called. Want to experiment with other events? Try changing `@click` to `@mouseover`. Now the function will be called any time you hover over the button

## Conditional Rendering with `v-if`

You're probably used to using ternary statements in your React code in order to conditionally render things. In Vue, if you want to show a DOM element only if some condition is true, you can use the simple `v-if` directive. Let's put a message on the screen if the greeting ends with at least 3 exclamation marks.

```html
<template>
  <div>
    <h1>{{ greeting }}</h1>
    <button @click="increaseExcitement">More Excitement</button>
    <div v-if="greeting.endsWith('!!!')">
      <p>Ok, we're sufficiently excited!</p>
    </div>
  </div>
</template>
```

Want to show something else if that condition is not true? No problem. There is also a `v-else` directive.

```html
<template>
  <div>
    <h1>{{ greeting }}</h1>
    <button @click="increaseExcitement">More Excitement</button>
    <div v-if="greeting.endsWith('!!!')">
      <p>Ok, we're sufficiently excited!</p>
    </div>
    <div v-else>
      <p>We're starting to get a little excited...</p>
    </div>
  </div>
</template>
```

If you have more than 2 conditions there is also a `v-else-if` directive that behaves how you probably expect. You can read about in the [vue docs](https://vuejs.org/guide/essentials/conditional.html#v-else-if)

## Template Syntax: Attribute Binding

We saw how we can dynamically render text in our template using _**text interpolation**_. Now let's look at how we can bind to HTML attributes like an image `src` for example. Let's create an image that will change once our users have reached sufficient excitement levels. Let's start by adding another variable in our `script` section

```js
const imageSrc = ref("https://media.giphy.com/media/wsXVAJY8ibkqBSmjEF/giphy.gif")
```

Now we'll create an `<img>` tag and bind that string to its `src` attribute.

```html
<template>
  <div>
    <h1>{{ greeting }}</h1>
    <button @click="increaseExcitement">More Excitement</button>
    <div v-if="greeting.endsWith('!!!')">
      <p>Ok, we're sufficiently excited!</p>
    </div>
    <div v-else>
      <p>We're starting to get excited...</p>
    </div>
    <img :src="imageSrc" alt="Excitement Image" />
  </div>
</template>
```

Notice that the syntax here is different than when we did text interpolation earlier. Instead of double curly brackets, we take the attribute that we want to bind to (in this case our `src` attribute) and we put a colon `:` in front of it. Once you do that, Vue will evaluate any JavaScript expression inside the quotes. Let's look at a more verbose example and bind to the `alt` attribute on the image

```html
<img
  :src="imageSrc"
  :alt="greeting.endsWith('!!!') ? 'Excitement' : 'Anticipation'"
/>
```

Now let's see what happens when we programmatically change the value of `imageSrc`. Let's update the `increaseExcitement` method to check for 3 exclamation marks and conditionally update `imageSrc`

```js
const increaseExcitement = () => {
  greeting.value += "!";

  if (greeting.value.endsWith("!!!")) {
    imageSrc.value = "https://media.giphy.com/media/2alKkyRFPKRSU/giphy.gif";
  }
}
```

## Final Notes

In the class intro I made this claim

> "The Vue community also largely agrees on how Vue apps should be built"

I wrote this for the first iteration of this class back in 2020 and, for better or worse, in the last few years this has become slightly less true. Since that time, we've seen a major version release of Vue 3. With this new version, we now have two "flavors" of managing our `script` section in our components. What we've seen in this lesson (and what we'll continue to use) is referred to as the _**Composition API**_ using script _**setup**_. The older alternative to the Composition API--which we will not be covering--is called the _**Options API**_. The Options API is still supported by the Vue team and they currently have no plans to deprecate it, but I've chosen the Composition API for this class because the Vue team and the community have decided this is a the future for Vue development. 

If you're asking for help from another Vue developer or an AI chatbot, it will be important to include the context that your components are using the Composition API with script setup.

**NOTE:** You'll notice in the Vue docs that in the navbar there is a toggle to show how the feature you're viewing works with the Options API or the Composition API

## Practice

Use the [play.vuejs.org](https://play.vuejs.org) site to practice writing a simple Single File Component. Try out one of the following exercises

<details>
  <summary>Framework Picker (Easier)</summary>

  ### Framework Picker Instructions
  _This exercise has you building a simple component that prompts the user to click the name of their favorite JavaScript framework_

  Give the user 3 buttons to click with the text `Angular`, `Vue`, and `React`. 

  When they click a button, a short dynamic message should appear along with the logo of the selected framework

![](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/Framework_Picker.gif)
</details>

<details>
  <summary>Weather Forecast (Harder)</summary>

### Weather Forecast Instructions

_This exercise has you building a simple component that shows the current weather of the location they click on_

Give the user 4 buttons to click 

- Los Angeles 
- Nashville 
- New York 
- Current Location 

  Build a component that fetches the current weather from the [Open Meteo](https://open-meteo.com/en/docs) API.

When the user clicks a button, the component will fetch the current weather from the [Open Meteo](https://open-meteo.com/en/docs) API for that location and display it on the screen. 

The URL you'll request will look something like this

```
https://api.open-meteo.com/v1/forecast?latitude=36.16&longitude=-86.78&current_weather=true&temperature_unit=fahrenheit
```

Here are the coordinates of each of those cities

| City        | Latitude | Longitude |
|-------------|----------|-----------|
| Los Angeles | 34.05    | -118.24   |
| Nashville   | 36.16    | -86.78    |
| New York    | 40.71    | -74       |

#### Hints

1. For getting the user's current location, use the [getCurrentPosition](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/getCurrentPosition) function
2. The response object you'll get from the Open Meteo API will include a `weathercode` property. At the very bottom of the [documentation site](https://open-meteo.com/en/docs) you'll see how to use that code to find the actual human-readable description of the current weather

</details>