![Vue Logo](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/banner.jpg)

[![](https://img.shields.io/badge/component-v--for-green?logo=vue.js)](https://vuejs.org/guide/essentials/list.html)
[![](https://img.shields.io/badge/component-props-green?logo=vue.js)](https://vuejs.org/guide/components/props.html#props)
[![](https://img.shields.io/badge/component-class_binding-green?logo=vue.js)](https://vuejs.org/guide/essentials/class-and-style.html#class-and-style-bindings)
[![](https://img.shields.io/badge/component-emit_custom_events-green?logo=vue.js)](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits)
[![](https://img.shields.io/badge/component-computed_properties-green?logo=vue.js)](https://vuejs.org/guide/essentials/computed.html)

# Making a simple Phonebook app

In this lesson we're going to use multiple components to make a simple Phonebook application.

> **Learning Objectives**: By the end of this chapter you should know how to
>
> - Create a new Vue application
> - Use multiple components together
> - Render lists using `v-for`
> - Create forms and bind to inputs using `v-model`
> - Pass data to child components using `props`
> - emit custom events to parent components
> - Use class binding to conditionally add CSS to an HTML element
> - Define computed properties on a component

## Creating a new Vue app

`cd` into the directory you'd like to create your application and run

```sh
npm create vue@3
```

This will take you through the project setup and prompt you for a couple settings. Answer with the following responses

|           Prompt           |     Answer           |
| :------------------------: | :------------------: |
| Project Name           | phonebook |
| Add Typescript         | No        |
| Add JSX Support        | No        |
| Add Vue Router         | No        |
| Add Pinia              | No        |
| Add Vitest             | No        |
| Add End to End Testing | No        |
| Add ESLint             | Yes       |
| Add Prettier           | Yes       |

This will scaffold a new application. Once it's finished `cd` into the `phonebook` directory and run `npm install` to install the dependencies. Afterwards you can run `npm run dev` to launch the application and see what it looks like out of the box. 

## Removing boilerplate code

We'll end up deleting a decent bit of this boilerplate code but before we do let's take a look at the start files and the folder structure.

**ESLint & Prettier** - At the root we've got some configuration files for ESLint and Prettier. These are tools that we requested during the project setup that will help with linting and formatting our code so that it looks clean and adheres to some JS and Vue best practices. 

**Vite Config** - Vite is a powerful tool that will help us compile and bundle our code when we're ready to deploy it. We'll be creating a lot of `.vue` files and those will eventually need to be transformed into normal javascript files before they can be deployed. We'll talk more about this process in a later lesson, but it's unlikely that you'll have to modify anything in this file for any projects in this course.

**index.html** - In the root of the application you'll find the index.html file. You'll notice it's pretty bare bones except a script tag and a single `<div id="app"></div>` that we'll mount our Vue application onto.

**main.js** - This script is the entry point of our whole application. You'll notice that we're able to import a CSS file at the top of this file. This is made possible by Vite. We're also able to import `.vue` files. We're importing the `App.vue` file so that we can mount it to that `div` element we saw in the `index.html` file. This process is what bootstraps our whole application.

**assets folder** - Inside `/src/assets/` there are some boilerplate css and svg files. We won't be needing these so you can remove all the code inside `main.css` and then delete the `base.css` and `logo.svg` files

**components** - We'll eventually get around to creating our own components, so let's go ahead and delete all the boilerplate files underneath this folder and all it's subdirectories

**App.vue** - This is our top level component. Let's get rid of most of this and replace it with a simple `Vue Phonebook` header

```vue
<script setup></script>

<template>
  <h1>Vue Phonebook</h1>
</template>

<style scoped></style>
```

In your browser you should just be seeing the "Vue Phonebook" header and your console should be free of errors (you may need to refresh)

## Adding sample data

We'll want some data that we can immediately render, so let's create a file with some mock contacts. Add a file named `sampleData.js` to the `src` folder and add this code

> **NOTE**: If you ever need mock data like this, tools like [Mockaroo](https://www.mockaroo.com/) are really helpful 👍 

```js
export default [
  {
    id: 1,
    firstName: 'Verene',
    lastName: 'Corneck',
    email: 'vcorneck0@vk.com',
    phoneNumber: '(659)-764-0595'
  },
  {
    id: 2,
    firstName: 'Fraser',
    lastName: 'Rudeforth',
    email: 'frudeforth1@reverbnation.com',
    phoneNumber: '(722)-875-7721'
  },
  {
    id: 3,
    firstName: 'Uriah',
    lastName: 'Meriguet',
    email: 'umeriguet2@google.nl',
    phoneNumber: '(472)-123-1005'
  },
  {
    id: 4,
    firstName: 'Giustino',
    lastName: 'Lent',
    email: 'glent3@theatlantic.com',
    phoneNumber: '(433)-838-7545'
  },
  {
    id: 5,
    firstName: 'Tammie',
    lastName: 'Boon',
    email: 'tboon4@mac.com',
    phoneNumber: '(860)-425-7729'
  },
  {
    id: 6,
    firstName: 'Luis',
    lastName: 'Solloway',
    email: 'lsolloway5@sfgate.com',
    phoneNumber: '(490)-769-3162'
  },
  {
    id: 7,
    firstName: 'Drud',
    lastName: 'Raunds',
    email: 'draunds6@smugmug.com',
    phoneNumber: '(435)-930-6795'
  },
  {
    id: 8,
    firstName: 'Grete',
    lastName: 'Bretelle',
    email: 'gbretelle7@hud.gov',
    phoneNumber: '(522)-589-1589'
  }
]
```

Now let's import this data into our `App.vue` component and save it as a `ref`. Then let's render it in a `<pre>` tag just to make sure everything has been set up correctly.

```vue
<script setup>
import { ref } from 'vue'
import sampleData from './sampleData'

const contacts = ref(sampleData)
</script>

<template>
  <h1>Vue Phonebook</h1>
  <pre>{{ contacts }}</pre>
</template>

<style scoped></style>
```

If everything worked correctly you should see a dump of your mock contacts on the screen.

## Adding a CSS framework

Before we go any further, we can do ourselves a favor by bringing in a CSS framework to save ourselves some time writing our own styles. There are of course a ton of good options out there but for this exercise I chose to go with [Bulma](https://bulma.io/) since it looks nice and is very easy to set up. Simply add this line to your `main.css` file

```css
@import "https://cdn.jsdelivr.net/npm/bulma@0.9.4/css/bulma.min.css";
```

If it was added correctly you should see that the font face of your `h1` has changed.

For this app we're not going to do anything to customize Bulma, and instead we'll just stick with the defaults that it's picked out. To use it, we simply add the appropriate css classes to our elements. For example, add these classes to your `h1`

```html
<h1 class="is-size-1 has-text-centered has-text-info">Vue Phonebook</h1>
```

These 3 classes have changed the header's size, alignment, and color.

## Creating and using components

When we make front end applications it's an important skill to recognize what should become its own component. If we refer back to the sample application, can you spot which sections should be defined as separate components?

There isn't always a perfect answer but for this app, a good choice would be to make the form and the contact list separate components. Each contact item in the list of contacts might also be a separate component.

Inside the `components/` folder create files for `ContactForm.vue`, `ContactList.vue`, and `ContactListItem.vue` and stub out an empty component in each like this

> **NOTE:** If you accidentally deleted your `components` directory in an early step, just make a new one inside the `src` directory

```vue
<script setup></script>

<template>
  <div>Contact Form</div> <!--Change this to the name of the component -->
</template>

<style scoped></style>
```

> **NOTE:** Best practice is to name your component files using PascalCasing and to avoid using a single word name (e.g. `Contact.vue` would be considered a bad name)

Now that we've got components stubbed out let's see how we can use them. Inside `App.vue` we'll import the `ContactForm` and `ContactList` components inside our script, and then use them in our template

> App.vue

```vue
<script setup>
import { ref } from 'vue'
import ContactForm from './components/ContactForm.vue'
import ContactList from './components/ContactList.vue'
import sampleData from './sampleData'

const contacts = ref(sampleData)
</script>

<template>
  <h1 class="is-size-1 has-text-centered has-text-info">Vue Phonebook</h1>
  <div class="container px-4">
    <div class="columns">
      <div class="column">
        <ContactForm />
      </div>
      <div class="column">
        <ContactList />
      </div>
    </div>
  </div>
</template>

<style scoped></style>
```

You should now see each of the stubbed out components in your browser.

## Passing props to child components

Let's build out the `ContactList` component. Before we get to anything programatic, we can stub out a nice looking panel using some Bulma classes

> ContactList.vue

```vue
<script setup></script>

<template>
  <div class="panel is-success">
    <div class="panel-heading">Contacts</div>
    <div class="panel-block">
        Contacts will go here...
    </div>
  </div>
</template>

<style scoped></style>
```

The ContactList needs to know about the `contacts` array which is one level up our component tree inside `App.vue`. If this were a React application, you might be thinking that we should use "props". Well, you'd be correct here too! Vue components also accept props. They can specify which props they will accept using the built in `defineProps` function. Add this to your `ContactList` component to declare that it will accept a prop named `contacts`

> ContactList.vue

```vue
<script setup>
const props = defineProps(['contacts'])
</script>
```

> **NOTE:** Notice that we didn't have to import the `defineProps` function. This is a special function that is part of Vue's composition API that doesn't require an `import` statement

This code just means that `ContactList` is _expecting_ a list of contacts to be passed to it, but we still need to actually pass it. Back in `App.vue` we can pass down the `contacts` array. The syntax for this is the same as any other attribute binding that we've seen already

> App.vue

```vue
<ContactList :contacts="contacts"/>
```

This is a good opportunity to use the Vue Devtools to see if everything is wired up correctly. Find the Vue tab in your browsers devtools and inspect the `ContactList` component. If everything is correct you should see the contacts array show up as part of the component's props.

## Using `v-for` to render a list

Inside our `ContactList` component we've got our array of contacts and we want to render something for each one. For this we use Vue's `v-for` directive. For now let's just render the person's first name

> ContactList.vue

```vue
<script setup>
const props = defineProps(['contacts'])
</script>

<template>
  <div class="panel is-success">
    <div class="panel-heading">Contacts</div>
    <div class="panel-block">
      <div v-for="contact in props.contacts" :key="contact.id">
        {{ contact.firstName }}
      </div>
    </div>
  </div>
</template>

<style scoped></style>
```

Notice that, just like React, we need to specify a `key` attribute when we are rendering things iteratively. This is so Vue can efficiently keep track of items that might get added or removed from the list.

It seems like our Bulma panel is using flexbox with a direction of row, so let's add some classes to make sure it's flexed in a column and align the items to stretch the whole width of the panel

```vue
<div class="panel-block is-flex is-flex-direction-column is-align-items-stretch">
  <div v-for="contact in props.contacts" :key="contact.id">
    {{ contact.firstName }}
  </div>
</div>
``` 

