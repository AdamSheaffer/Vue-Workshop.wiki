![Vue Logo](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/banner.jpg)

[![](https://img.shields.io/badge/component-v--for-green?logo=vue.js)](https://vuejs.org/guide/essentials/list.html)
[![](https://img.shields.io/badge/component-v--model-green?logo=vue.js)](https://vuejs.org/guide/components/v-model.html)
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
> - Define computed variables on a component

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
    firstName: 'Verene',
    lastName: 'Corneck',
    email: 'vcorneck0@vk.com',
    phoneNumber: '(659)-764-0595'
  },
  {
    firstName: 'Fraser',
    lastName: 'Rudeforth',
    email: 'frudeforth1@reverbnation.com',
    phoneNumber: '(722)-875-7721'
  },
  {
    firstName: 'Uriah',
    lastName: 'Meriguet',
    email: 'umeriguet2@google.nl',
    phoneNumber: '(472)-123-1005'
  },
  {
    firstName: 'Giustino',
    lastName: 'Lent',
    email: 'glent3@theatlantic.com',
    phoneNumber: '(433)-838-7545'
  },
  {
    firstName: 'Tammie',
    lastName: 'Boon',
    email: 'tboon4@mac.com',
    phoneNumber: '(860)-425-7729'
  },
  {
    firstName: 'Luis',
    lastName: 'Solloway',
    email: 'lsolloway5@sfgate.com',
    phoneNumber: '(490)-769-3162'
  },
  {
    firstName: 'Drud',
    lastName: 'Raunds',
    email: 'draunds6@smugmug.com',
    phoneNumber: '(435)-930-6795'
  },
  {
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
      <div v-for="contact in props.contacts" :key="contact.phoneNumber">
        {{ contact.firstName }}
      </div>
    </div>
  </div>
</template>

<style scoped></style>
```

Notice that, just like React, we need to specify a `key` attribute when we are rendering things iteratively. This is so Vue can efficiently keep track of items that might get added or removed from the list. If our contact objects had IDs, that'd be a better choice to use as the key, but for now we'll just assume that each contact in our phonebook will have a unique phone number

It seems like our Bulma panel is using flexbox with a direction of row, so let's add some classes to make sure it's flexed in a column and align the items to stretch the whole width of the panel

```vue
<div class="panel-block is-flex is-flex-direction-column is-align-items-stretch">
  <div v-for="contact in props.contacts" :key="contact.phoneNumber">
    {{ contact.firstName }}
  </div>
</div>
``` 

Now instead of rendering just a `div` element with the contact's first name, let's render a `ContactListItem` component for each contact. We'll need to set this component up to accept a single contact object as a prop and then have the `ContactList` pass it in. Update the components to the following. If everything works correctly you should see no difference on the screen.

> ContactListItem.vue

```vue
<script setup>
const props = defineProps(['contact'])
</script>

<template>
  <div>
    {{ props.contact.firstName }}
  </div>
</template>

<style scoped></style>
```

> ContactList.vue

```vue
<script setup>
import ContactListItem from './ContactListItem.vue'

const props = defineProps(['contacts'])
</script>

<template>
  <div class="panel is-success">
    <div class="panel-heading">Contacts</div>
    <div class="panel-block is-flex is-flex-direction-column is-align-items-stretch">
      <div v-for="contact in props.contacts" :key="contact.phoneNumber">
        <ContactListItem :contact="contact" />
      </div>
    </div>
  </div>
</template>

<style scoped></style>
```

We can now once again inspect the component tree in the Vue Devtools and see that our `App` component has two children--`ContactForm` and `ContactList`, and that `ContactList` now has 8 children--one for each of the contacts.

## Using `computed` to create the contact initials

In our sample application we have the contact's initials inside a circle avatar on the left. Since we can use full Javascript expressions in our Vue templates, one way we could do this is by putting this long expression inside our text interpolation

```vue
<div>
  {{ `${props.contact.firstName[0]} ${props.contact.lastName[0]}` }}
</div>
```

Personally I think this is a bit ugly as a single line, and when we have this much Javascript code I'd prefer to put this sort of logic inside the `script` section of our component. After all, the nice thing about Vue Single File Components is that we have separation of concerns--I want to put my logic in the `script` section and just keep my template as mostly markup.

Values like the contact's initials can be thought of as **computed** values--meaning that they can be computed from pieces of state like our contact. They themselves are not really state variables, and instead they are values that can be _derived_ from state variables. Another example would be the contact's full name. Vue gives us a function called `computed` to define these sort of variables. 

> ContactListItem.vue

```vue
<script setup>
import { computed } from 'vue'

const props = defineProps(['contact'])

const initials = computed(() => {
  const firstInitial = props.contact.firstName[0]
  const lastInitial = props.contact.lastName[0]
  return firstInitial + lastInitial
})

const fullName = computed(() => {
  return `${props.contact.firstName} ${props.contact.lastName}`
})
</script>

<template>
  <div class="is-flex is-align-items-center">
    <div>{{ initials }}</div>
    <div>{{ fullName }}</div>
  </div>
</template>

<style scoped></style>
```

Our `initials` and `fullName` variables are computed values. They are also reactive variables, meaning that if the value of `contact` ever changed, they would also be updated.

Let's take a minute and finish the template for the `ContactListItem` component and add some Bulma styling to it. **NOTE**: We'll add the REMOVE button here but we're not going to add any click handler to it just yet

> ContactListItem.vue

```vue
<script setup>
import { computed } from 'vue'

const props = defineProps(['contact'])

const initials = computed(() => {
  const firstInitial = props.contact.firstName[0]
  const lastInitial = props.contact.lastName[0]
  return firstInitial + lastInitial
})

const fullName = computed(() => {
  return `${props.contact.firstName} ${props.contact.lastName}`
})
</script>

<template>
  <div class="is-flex is-align-items-center py-1">
    <div class="has-background-info has-text-light mr-3 initials">
      <div class="has-text-weight-bold">{{ initials }}</div>
    </div>
    <div class="is-flex-grow-1">
      <p class="is-size-5">
        {{ fullName }}
      </p>
      <div class="is-size-7 has-text-grey">
        <span class="has-text-weight-semibold">Email:</span> {{ props.contact.email }}
      </div>
      <div class="is-size-7 has-text-grey">
        <span class="has-text-weight-semibold">Phone:</span> {{ props.contact.phoneNumber }}
      </div>
    </div>
    <button class="button is-danger is-light is-small">Remove</button>
  </div>
</template>

<style scoped>
.initials {
  border-radius: 50%;
  width: 3rem;
  height: 3rem;
  display: flex;
  justify-content: center;
  align-items: center;
}
</style>
```

## Building forms with `v-model`

When building forms, we need to learn how to bind the values of our input elements to object properties in our Javascript code. Inside our `ContactForm` we can create a form object as a ref and default all the values to empty strings

> ContactForm.vue

```vue
<script setup>
import { ref } from 'vue';

const form = ref({
  firstName: '',
  lastName: '',
  email: '',
  phoneNumber: ''
})
</script>
```

Next we'll want to add 4 `input` elements to our template and bind the input values to the object's properties. To do this in Vue we can use the `v-model` directive on the input elements and pass which property we want to bind

```vue
<input v-model="form.firstName" />
```

In our template let's create another panel with Bulma classes and stub out a form with 4 inputs that bind to each of the object's properties using `v-model`

> ContactForm.vue

```vue
<template>
  <div class="panel is-success">
    <div class="panel-heading">Add Contact</div>
    <div class="panel-block">
      <form>
        <input v-model="form.firstName" type="text" />
        <input v-model="form.lastName" type="text" />
        <input v-model="form.email" type="text" />
        <input v-model="form.phoneNumber" type="text" />
      </form>
    </div>
  </div>
</template>
```

If you open up the Vue devtools and inspect the `ContactForm` component you should now be able to see that the property values of our `form` object change as we type in the text boxes. This means that we are successfully binding the form to the inputs.

Before we get to submitting the form let's give it a little Bulma love to make it look a bit nicer

> ContactForm.vue

```vue
<template>
  <div class="panel is-success">
    <div class="panel-heading">Add Contact</div>
    <div class="panel-block">
      <form class="is-flex is-flex-direction-column is-flex-grow-1 mt-3">
        <div class="field">
          <label class="label">First Name</label>
          <div class="control">
            <input v-model="form.firstName" type="text" class="input" placeholder="First Name" />
          </div>
        </div>
        <div class="field">
          <label class="label">Last Name</label>
          <div class="control">
            <input v-model="form.lastName" type="text" class="input" placeholder="Last Name" />
          </div>
        </div>
        <div class="field">
          <label class="label">Email</label>
          <div class="control">
            <input v-model="form.email" type="text" class="input" placeholder="Email" />
          </div>
        </div>
        <div class="field">
          <label class="label">Phone Number</label>
          <div class="control">
            <input
              v-model="form.phoneNumber"
              type="text"
              class="input"
              placeholder="Phone Number"
            />
          </div>
        </div>
      </form>
    </div>
  </div>
</template>
```

## Emitting events

Let's submit our contact form. We know that we'll need a submit button and an event handler so let's add the button to the template and stub out an empty function in the script.

> ContactForm.vue

```vue
<script setup>
// ...code omitted...

const handleSubmit = () => {}
</script>
```

```vue
<form @submit.prevent="handleSubmit" class="is-flex is-flex-direction-column is-flex-grow-1 mt-3">

  <!-- ...code omitted... -->

  <button type="submit" class="button is-link is-info">Add Contact</button>
</form>
```

There's a couple things to note here. The first is that we're not binding to the button's `click` event. Instead we're binding to the form's `submit` event. This is generally better UX since this allows users to either click the button or press the `Enter` key. The second thing to notice is that the `submit` event we're binding to has what's called a **modifier** on it of `.prevent`. If we didn't add this modifier and just used `@submit="handleSubmit"` we'd have to add a line to the `handleSubmit` function that called a `preventDefault()`. Vue recognizes this is a common pattern and has given us a nice concise alternative.

So now we have the problem where we want to add our new contact to the list of contacts, but the `contacts` array lives in the parent component. The `ContactForm` needs a way to notify the `App` component that the form has been submitted.

We can do this by **emitting** an event from our component.  We define these events similar to the way we define props. Vue has a special `defineEmits` function (which you also don't have to import). Update the script section of our `ContactForm` to the following

> ContactForm.vue

```vue
<script setup>
import { ref } from 'vue'

const emit = defineEmits(['submit'])

const form = ref({
  firstName: '',
  lastName: '',
  email: '',
  phoneNumber: ''
})

const handleSubmit = () => {
  emit('submit', form.value)
}
</script>
```

At the top of our script we're declaring that this component has a custom event named "submit". And in our `handleSubmit` function we are emitting that event and passing along the form object. 

Now that we've done this, the parent component can now listen for this event. Update the `App.vue` component to listen for the `ContactForm`'s custom `submit` event. The following code defines a new `addContact` function which will be called whenever that event fires

> App.vue

```vue
<script setup>
import { ref } from 'vue'
import ContactForm from './components/ContactForm.vue'
import ContactList from './components/ContactList.vue'
import sampleData from './sampleData'

const contacts = ref(sampleData)

const addContact = (contact) => {
  contacts.value = [...contacts.value, contact]
}
</script>

<template>
  <div>
    <h1 class="is-size-1 has-text-centered has-text-info">Vue Phonebook</h1>
    <div class="container px-4">
      <div class="columns">
        <div class="column">
          <ContactForm @submit="addContact" />
        </div>
        <div class="column">
          <ContactList :contacts="contacts" />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
```

Submitting the form should now add the new contact to the list!

You've now seen both the ways data can flow through our component tree. Components can pass data down to their children via `props` and child components can send data back up to their parent via `emits`. Once you're comfortable with this pattern, creating rich applications in Vue will be a breeze.

With your new Vue knowledge see if you can make the following functionality work:

- Using `emit`, make the "Remove" button delete that contact from the list (Hint: You'll need to emit 2 levels up)
- Using `v-model` and `computed`, add a search input to the ContactList that will filter the list of contacts

## Using class binding to show input validations

We can improve our form a little bit by adding some small validations. In the future if you find yourself needing more robust form validation, there are a number of excellent packages out there to help such as [VeeValidate](https://vee-validate.logaretm.com/v3/), [Vuelidate](https://vuelidate-next.netlify.app/), and [FormKit](https://formkit.com/); but for now let's just add a couple small rules to our form. Let's make the first name and the phone number of the form required. We'll want to 1) disabled the submit button until the form is valid and 2) provide some visual feedback by making the input boxes red if they're empty.

Disabling the input button is simple enough. We can create a computed variable called `formIsValid` and use it to bind to the button's `disabled` attribute.

> ContactForm.vue

```javascript
const formIsValid = computed(() => {
  return Boolean(form.value.firstName && form.value.phoneNumber)
})
```

```vue
<button
  :disabled="!formIsValid"
  type="submit"
  class="button is-link is-info is-align-self-flex-start mt-3"
>
  Add Contact
</button>
```

As for styling the input boxes, Bulma will add a red border to our text field if we add a `is-danger` class to it. We can see this if we hardcode it in

```vue
<input
  v-model="form.firstName"
  type="text"
  class="input is-danger"
  placeholder="First Name"
/>
```

But we only want that class present if the input is empty. Vue lets us conditionally add css classes based on a true/false value. The syntax for it looks like this

```vue
<input
  v-model="form.firstName"
  type="text"
  class="input"
  :class="{ 'is-danger': !form.firstName }"
  placeholder="First Name"
/>
```

Notice we're binding an object literal to the `class` attribute where the property name is the class that will be added or removed based on the whether or not the value is true. What we're saying here is that if the expression `!form.firstName` is true, then add the `is-danger` class to the input. 

You might also want to use `v-if` to conditionally show some help text underneath the input to let the user know why it's in an invalid state

```vue
<input
  v-model="form.firstName"
  type="text"
  class="input"
  :class="{ 'is-danger': !form.firstName }"
  placeholder="First Name"
/>
<p v-if="!form.firstName" class="help is-danger">First Name is required</p>
```

Now add the same logic to the phone number field.

## Final touches

> At this point we've covered all the learning objectives for this lesson and you're welcome to explore the project vault for more exercises. This section is optional

There are a couple things we might want to touch up before we call this app complete. For the final touches we can

1. Clear the contact form once the user submits it 
2. Add some kind of data persistence to the app so that when we refresh the page it doesn't reset all our contacts
3. Add a input mask on the phone number input to make users conform to a specific phone number pattern 

To clear the form, simply reset all the properties on the form object inside the `handleSubmit` function

> ContactForm.vue

```vue
const handleSubmit = () => {
  emit('submit', form.value)
  form.value = {
    firstName: '',
    lastName: '',
    email: '',
    phoneNumber: ''
  }
}
```

Now try submitting the form and confirming that the inputs get reset.

As for persisting the changes we make to our contact list, it's out of scope for now to set up an entire database or backend to store all our data. Instead let's just keep our contacts array in local storage.

Inside `App.vue` whenever we add a new contact or delete a contact, let's update local storage with the new list

> **NOTE**: Your handler for deleting a contact might look different than mine depending on how you implemented it

```vue
<script setup>
import { ref } from 'vue'
import ContactForm from './components/ContactForm.vue'
import ContactList from './components/ContactList.vue'
import sampleData from './sampleData'

const contacts = ref(sampleData)

const setContactsInLocalStorage = () => {
  localStorage.setItem('contacts', JSON.stringify(contacts.value))
}

const addContact = (contact) => {
  contacts.value = [...contacts.value, contact]
  setContactsInLocalStorage()
}

const deleteContact = (contact) => {
  contacts.value = contacts.value.filter((c) => c.id !== contact.id)
  setContactsInLocalStorage()
}
</script>
```

> **NOTE**: While it's not part of the learning objectives, Vue has a feature called [watch](https://vuejs.org/guide/essentials/watchers.html#basic-example) that would also be a good option for handling this

If you inspect your local storage values in your devtools (by checking the Applications tab in Chrome or the Storage tab in Firefox) you should see the values get added/updated as you add and remove contacts. But if we were to refresh the browser now, it's still not showing our previously added contacts. That's because we need to load them in initially. Instead of initializing our `contacts` array to our sample data, we can initialize it to what we have in local storage. Change your `contacts` variable to look like this

> App.vue

```vue
const contacts = ref(JSON.parse(localStorage.getItem('contacts')))
```

Now everything should be working correctly and any changes you make to your contact list should survive a page refresh

Our last step is to add an input mask to the phone number field. Input masks are handy when you want your user inputs to conform to a certain pattern. It's hard to create a pattern that works with every phone number in the world, so we're going to make it easy on ourselves and just say that the numbers should be in the following format

```
(###)-###-####
```

To implement this we're going to bring in an npm package called [Maska](https://beholdr.github.io/maska/#/) that will make this easy. Start by installing the package

```
npm i maska
```

Now at the top of the `ContactForm` component add the following `import` statement

```js
import { vMaska } from 'maska'
```

Now it's as easy as adding `v-maska` and `data-maska` attributes on the phone number input element

```vue
<input
  v-model="form.phoneNumber"
  v-maska
  data-maska="(###)-###-####"
  type="text"
  class="input"
  :class="{ 'is-danger': !form.phoneNumber }"
  placeholder="Phone Number"
/>
```

Try typing in the phone number input field now and you should see how the text transforms as you type

