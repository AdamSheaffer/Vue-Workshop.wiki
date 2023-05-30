![Vue Logo](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/banner.jpg)

[![](https://img.shields.io/badge/router-route_definitions-orange?logo=vue.js)](https://router.vuejs.org/guide/#javascript)
[![](https://img.shields.io/badge/dynamic-routes_definitions-orange?logo=vue.js)](https://router.vuejs.org/guide/essentials/dynamic-matching.html)
[![](https://img.shields.io/badge/router-lifecycle_methods-green?logo=vue.js)](https://vuejs.org/guide/essentials/lifecycle.html#lifecycle-diagram)

# Creating multiple views with Vue Router

So far in this course we've only created applications with a single view. Over the next two lessons we're going to build a multipage blogging app called _Scribble_. We'll leverage the vue-router package to handle routing and navigation. We'll also be using Firebase for data persistence, authentication, and file upload storage.

> **Learning Objectives**: By the end of this chapter you should know how to
>
> - Define routes in a Vue application
> - Navigate to routes using links and programmatic navigation
> - Reference URL route params in your components
> - Create a Firebase database and connect to it from your application

## Project Setup

Creating the project will be similar to our previous ones except we'll be selecting "Yes" when prompted about using vue-router

```
npm create vue@3
```

|           Prompt           |     Answer           |
| :------------------------: | :------------------: |
| Project Name           | scribble  |
| Add Typescript         | No        |
| Add JSX Support        | No        |
| Add Vue Router         | **Yes**   |
| Add Pinia              | No        |
| Add Vitest             | No        |
| Add End to End Testing | No        |
| Add ESLint             | Yes       |
| Add Prettier           | Yes       |

After the project is created, install the following 4 packages

```
npm install firebase primevue primeflex primeicons
```

## Inspecting the boilerplate code

Before we start to delete all the boilerplate code that was scaffolded for us, let's take a look at what's different now that we selected `vue-router` in the project setup.

First, if we take a look at our dependencies in the `package.json` you'll notice that `vue-router` has been added to the project. 

Next, you'll notice that we have a `views` directory that we didn't have in our previous projects. The `views` directory is where we'll define our top level components for each page. In the boilerplate code, there is a Home Page and an About Page, and therefore there are corresponding `HomeView.vue` and `AboutView.vue` components. 

We also have a new `router` directory with an `index.js` file. Inside here you can get a glimpse at how we will be defining our routes. We'll simply be mapping URL paths to specific components.

Finally you can see in the `main.js` file we're importing that `router` object and telling our Vue app to use it by calling

```js
app.use(router)
```

## Removing the boilerplate code

Follow these steps to remove all the boilerplate code and put our application in a nice initial state.

- Remove the files inside the `components` and `views` directories (but keep the folders)
- In the `assets` directory, delete `base.css` and `logo.svg`. Then remove all the code from `main.css` and replace it with the following code. These are just the 3 google fonts we'll be using for our Scribble app
```css
@import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,200;0,400;0,700;1,200;1,400&family=Baskervville:ital@0;1&family=Pacifico&display=swap');

html {
  font-family: 'Barlow Condensed', sans-serif;
}

#brand {
  font-family: 'Pacifico', cursive;
}

```
- In `main.js` add all the import statements for primevue/primeflex/primeicon and tell the Vue application to use the PrimeVue plugin

```js
import 'primeflex/primeflex.css'
import 'primeicons/primeicons.css'
import PrimeVue from 'primevue/config'
import 'primevue/resources/primevue.min.css'
import 'primevue/resources/themes/mdc-light-indigo/theme.css'
import './assets/main.css'

import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

const app = createApp(App)

app.use(router)
app.use(PrimeVue)

app.mount('#app')
```

- Replace all the code inside `App.vue` with the following

```vue
<script setup></script>

<template>
  <header>
    <h1 id="brand" class="text-center text-6xl text-primary mb-2">Scribble</h1>
  </header>

  <div class="main mx-auto">
    <RouterView />
  </div>
</template>

<style scoped>
.main {
  max-width: 60rem;
}
</style>
```

- Inside `router/index.js` clear out the items in the `routes` array so it's empty

```js
const router = createRouter({
  // ...
  routes: []
})
```

We should now have a blank slate and you should just see a blue cursive header when you serve the application.

## Stubbing out all the routes

If we reference the demo application we can see which routes we're going to need to define. The demo has the following pages:

- A Home route that shows a list of all the blog posts
- A Blog Details route that shows the content of a single blog post
- A Create route (you'll need to be logged in to get there)
- A Not Found route that you get to if you go to a bogus path

We'll start by stubbing each of these views out. These will still be normal components, but since they represent a page in our application, we'll define them in our new `views` directory. 

In the `views` directory, add 4 new files `HomeView.vue`, `CreatePostView.vue`, `PostView.vue`, and `NotFoundView.vue`. Stub out an empty script and template section for each and add the component name in the template so we can tell them apart e.g.

```vue
<script setup></script>

<template>
  <div>HomeView</div>
</template>
```

Now that we have 4 page views, it's just a matter of associating these components with specific routes. When we saw the boilerplate code earlier we caught a glimpse of how we do that. Go back into `router/index.js` and update the `router` object to include the routes for the HomeView and the CreateView. **NOTE:** The other 2 routes are slightly more complex, so we'll get to those next. 

> router/index.js

```js
const router = createRouter({
  // ...
  routes: [
    {
      path: '/',
      component: () => import('../views/HomeView.vue')
    },
    {
      path: '/create',
      component: () => import('../views/CreateView.vue')
    }
  ]
})
```

We've now associated our 2 routes with specific URLs. Take a look at the application in your browser and try changing the path in your URL bar. You can see that our application shows the HomeView component when the user is on `localhost:5173/` and the CreateView component when they go to `localhost:5173/create`. **NOTE:** Your URL port number may be something different that 5173.

So how is this happening? If we take a look back to our `App.vue` file, you'll see in the template we're using a component called `<RouterView>`. As you might expect from its name, this is a component that came with the `vue-router` package. Its job is to look at the the user's URL and dynamically display the correct component. 

As you go back and forth between the 2 routes in your browser, you'll notice that the top level header is always on the page. That's because in `App.vue` it's outside the `RouterView`. Think of `RouterView` as representing content that will change based on what page the user is on. So top level elements of your applications like a navbar, sidenav, header, footer, etc will likely go outside the `RouterView` since they should be present on every page.

## Defining dynamic routes

Let's define the route for our `PostView` component. If we go to the demo application and view a couple of posts, you'll see that the URL contains the ID of the post that you're viewing. This is what's called a **dynamic route**, and the ID in the URL is what's known as a **route parameter**.

When we define routes that have route parameters, we simply add a `:` followed by some variable name to represent that part of the path. Add this object to the `routes` array inside `router/index.js`

```js
{
  path: '/post/:id', 
  component: () => import('../views/PostView.vue')
}
```

Now in your browser go to `localhost:5173/posts/123` and you should see the `PostView` component. Changing the `123` in the URL to any string of characters will still result in showing the `PostView` component.

As you might expect, we'll eventually be using that ID in the url to fetch a specific post. So our `PostView` component will need a way to know what that value is. Update `PostView.vue` to the following 

```vue
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
</script>

<template>
  <div>PostView for {{ route.params.id }}</div>
</template>
```

Using the `useRoute` function we can get a lot of details about the current route the user is on. One of those details is the value of any route parameters in the URL. In your browser, try out changing the route parameter to a bunch of different values and you'll see the content on the page change along with it.

**NOTE:** The fact that we are using the `.id` property in `route.params.id` is only because we named it `id` back in our route definition. If we were to change it to something like `/post/:postId`, we would access that value as `route.params.postId`.

## Not Found routes

Currently if a user were to navigate to a path that doesn't exist, like `localhost:5173/blahhh`, they'd be met with an empty screen. This is because when the router sees a path that it doesn't know about, it simply renders nothing. Instead we'd like to show our users a 404 page. The way we do this is by defining a catch-all route at the very end of our `routes` array. The router will try to match on every other route first, and if it can't find a match, it will hit our catch-all 404 page and render that.

Inside `router/index.js` add this as the last object in the `routes` array

```js
{
  path: '/:pathMatch(.*)*',
  component: () => import('../views/NotFoundView.vue')
}
```

> **NOTE:** The syntax for the path is a little weird. Personally I can never remember this and look it up every time I need to do it. Fortunately it's explicitly covered in the [Vue Router Docs](https://router.vuejs.org/guide/essentials/dynamic-matching.html#catch-all-404-not-found-route)

The 404 page will be the easiest view to style, so while we're here looking at it we might as well add the appropriate prime-flex class to make it look a little nicer

```vue
<script setup></script>

<template>
  <div class="flex justify-content-center text-center">
    <div>
      <h1 class="text-primary text-8xl mb-1">404</h1>
      <h3>NOT FOUND</h3>
    </div>
  </div>
</template>
```

## Adding links

Inside our `App.vue` component let's add a few links below the header. To do this, we'll use another component that comes with vue-router called `RouterLink`. This component accepts a `to` prop where we can pass the the link's URL and will look like this

```vue
<RouterLink to="/">Home Page</RouterLink>
```

Now update `App.vue` to add a `<nav>` element underneath the header that includes these 3 links with separators in between

```vue
<nav class="flex justify-content-center">
  <RouterLink to="/">EXPLORE</RouterLink>
  <div class="mx-2">|</div>
  <RouterLink to="/create">CREATE</RouterLink>
  <div class="mx-2">|</div>
  <RouterLink to="/post/123">SOME RANDOM POST</RouterLink>
</nav>
```

We've now got a working nav

## Styling links differently when the route is active

If you open the element inspector inside of your browser devtools and inspect the links, you'll see that what actually gets rendered is just an `<a>` tag. One cool thing that the `RouterLink` component does for us is it adds a couple CSS classes to those anchor tags when the user is currently on that route. Try clicking each of the links with the inspector open and notice that a `router-link-active` class gets added and removed as you navigate around. Because of this, we can add a CSS rule to our component for that class and add some different styling. Add the following to the style section in `App.vue`

```css
.router-link-active {
  font-weight: 700;
}
```

Now in our application the user has a visual cue in the navbar as to what page they are currently on

## Setting up a Firebase database

We'll be using Firebase's Firestore database to store our blog posts. Go to the [Firebase Website](https://console.firebase.google.com/) and create a new Firebase project named "Scribble". Once you're taken to your project's console, expand the `Build` menu in the sidebar and click Firestore Database. Click to create a new database and add a new collection called `posts`. Next click the Add Document button under the `posts` collection and have Firebase auto create an ID for us. We'll delete this object later so we'll just give it some dummy values, but we'll want to make sure it has these properties:

- `title` (string) - "Sample Title"
- `subtitle` (string) - "With a subtitle"
- `content` (string) - "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
- `authorId` (string) -  "fake_id"
- `authorName` (string) - "Dinn Djarin"
- `authorAvatar` (string) - "https://robohash.org/undequamanimi.png?size=50x50&set=set1"
- `imageUrl` (string) - "https://picsum.photos/600/400"
- `readTime` (number) - 5
- `publishDate` (timestamp) - *Timestamp today
- `tags` (array) - ["Vue", "Web Development", "FrontEnd"]

We really only need one document to get started, but feel free to create more sample data if you like.

## Configuring Firebase in our app

Inside the Project Settings page on the Firebase website we can find all the configuration variables that we'll need to add to our app. We'd like to avoid putting these values in our git repository so create a `.env.local` file and add the following variables. Include the values from your own firebase project

> .env.local

```
VITE_APP_API_KEY=replace_with_your_value
VITE_APP_AUTH_DOMAIN=replace_with_your_value
VITE_APP_PROJECT_ID=replace_with_your_value
VITE_APP_STORAGE_BUCKET=replace_with_your_value
VITE_APP_MESSAGING_SENDER_ID=replace_with_your_value
VITE_APP_APP_ID=replace_with_your_value
```

Now underneath the `src` directory, add a file named `firebase.js`. This is where we'll initialize firebase and export all the firebase services that we're going to use

> firebase.js

```js
import { initializeApp } from 'firebase/app'
import { collection, getFirestore } from 'firebase/firestore'

const firebaseConfig = {
  apiKey: import.meta.env.VITE_APP_API_KEY,
  authDomain: import.meta.env.VITE_APP_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_APP_PROJECT_ID,
  storageBucket: import.meta.env.VITE_APP_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_APP_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_APP_APP_ID
}

const app = initializeApp(firebaseConfig)

// Database
const db = getFirestore(app)
export const postsCollection = collection(db, 'posts')
```

For now, the only thing we're exporting from this file is a reference to our database's `postCollection`. The next step will be importing this from our `HomeView` so we can fetch all the posts in the collection

## Lifecycle hooks and fetching posts from the HomeView

In our `HomeView` component we know we'll eventually be storing an array of post objects, so let's go ahead and stub out that state variable

> HomeView.vue

```vue
<script setup>
import { ref } from 'vue'

const allPosts = ref([])
</script>
```

We want to fetch the posts from Firestore every time the user comes to this view. Vue gives us what's called component **lifecycle hooks**. They let us hook into certain events of the component. The most common event developers want to hook into is when the component is first mounted onto the DOM. For this we can use the `onMounted` function.

```js
import { ref, onMounted } from 'vue'

const allPosts = ref([])

onMounted(() => {
  // fetch posts here
})
```

> **NOTE:** If you're coming from a React background, this is the equivalent of the `useEffect` function and passing in an empty dependency array.

Since we're using the `RouterView`, our view components will regularly be added a removed from the DOM as the user navigates around. By using this `onMounted` function, we can be sure that every time our Home route becomes active we fetch the posts.

> **NOTE**: There are other lifecycle hooks that you might find handy that you can read about [here](https://vuejs.org/guide/essentials/lifecycle.html)

Add the following code to `onMounted` which makes a call to Firestore to fetch the posts

```js
import { getDocs } from 'firebase/firestore'
import { onMounted, ref } from 'vue'
import { postsCollection } from '../firebase'

const allPosts = ref([])

onMounted(async () => {
  const snapshot = await getDocs(postsCollection)
  const data = snapshot.docs.map((doc) => ({
    ...doc.data(),
    id: doc.id
  }))

  allPosts.value = data
})
```

Feel free to either `console.log` the data or inspect this `HomeView` component in the Vue Devtools to make sure that everything is coming in correctly.

## Creating a PostPreviewCard component

Now that we're getting our list of posts returned, let's render a preview of them and a link to each. 

We're going to use some PrimeVue components to help us out on these so take a quick moment to look at the documentation for each of these components

- [Card](https://primevue.org/card/)
- [Avatar](https://primevue.org/avatar/)
- [Tag](https://primevue.org/tag/)
- [Button](https://primevue.org/button/)

Inside the `components` directory, stub out a new component named `PostPreviewCard.vue` and set up the component to accept a `post` object as a prop

```vue
<script setup>
const props = defineProps(['post'])
</script>

<template>
  <div>Post Preview Card</div>
</template>
```

Now back in our `HomeView` we can iterate over all the posts and render a `PostPreviewCard` for each one. (NOTE: Don't forget to import the PostPreviewCard component before using it)

> HomeView.vue
```vue
<template>
  <div class="flex flex-column align-items-center mt-6">
    <PostPreviewCard v-for="post in allPosts" :key="post.id" :post="post" class="mb-4" />
  </div>
</template>
```

Let's start designing this preview component by putting everything inside the PrimeVue card. Take a look at the content we can put inside the `<Card>` component

```vue
<script setup>
import Card from 'primevue/card'
const props = defineProps(['post'])
</script>

<template>
  <Card>
    <template #header>Image goes here</template>

    <template #title>Title goes here</template>

    <template #subtitle>Subtitle goes here</template>

    <template #content>Metadata goes here</template>

    <template #footer>Link to post goes here</template>
  </Card>
</template>
```

These `<template>` tags that we're using in here are called [slots](https://vuejs.org/guide/components/slots.html). It's an advanced component feature that allows us to put custom content inside other components. Some components, like this Card component, have _named_ slots, which means that we can put content in very specific places within the component (in fact, the order doesn't matter--try shuffling these `template` tags in different order and it will still look the same). Lots of components that you'll get from component libraries like PrimeVue will leverage these slots, and their use will typically be documented alongside where they define their props and events. If you go to the API tab of the [Card component's docs](https://primevue.org/card/) you'll see the list of slots that are available

#### Card Header

For the header image we're going to use a `<div>` with a background image instead of an `<img>` tag so that we can easily get it cropped the way we want. In addition to some PrimeFlex classes, we'll add an inline `style` attribute to set the background image url to the post's `imageUrl` property.

```vue
...
<template #header>
  <div
    class="w-full h-10rem bg-primary bg-cover bg-center"
    :style="{ backgroundImage: `url(${props.post.imageUrl})` }"
  ></div>
</template>
...
```

#### Card Title and Subtitle

For the title and subtitle slots we're simply going to render out the post's `title` and `subtitle` property. (**NOTE:** The fact that these slots are named the same as the properties is just a coincidence)

```vue
...
<template #title>{{ props.post.title }}</template>
<template #subtitle>{{ props.post.subtitle }}</template>
...
```

#### Card Content
 
If we reference the demo application we can see that for the main content of the card we're going to render the following things

- Author avatar and name
- A Tag component for each item in `post.tags`
- The read time

Import the `Avatar` and `Tag` components from PrimeVue and then add the following code to the `content` slot

```vue
...
<template #content>
  <div>
    <div class="flex align-items-center text-xs mb-2">
      <Avatar :image="props.post.authorAvatar" shape="circle" />
      <span class="ml-2"><strong>Written by</strong> {{ props.post.authorName }}</span>
    </div>
    <div class="flex mb-3">
      <Tag v-for="tag in props.post.tags" :key="tag" class="mr-1" :value="tag"></Tag>
    </div>
    <div class="text-sm text-600">
      <i class="pi pi-clock"></i>
      <span class="ml-1"> Read Time: {{ props.post.readTime }}min </span>
    </div>
  </div>
</template>
...
```
 #### Card Footer

Lastly, our card just needs a link the post's details page. To do this we're just going to wrap a Button component in a RouterLink. (Don't forget to import the Button component from PrimeVue)

```vue
...
<template #footer>
  <RouterLink :to="`/post/${post.id}`">
    <Button outlined>Read Article</Button>
  </RouterLink>
</template>
...
```

Once you add this link we really don't have any need anymore for that link in the nav that says "Some Random Post", so feel free to delete that from `App.vue`

## Building the CreateView component

Let's switch over to the `CreateView` and start working on the form. We can start by creating a `form` variable using the `ref` function and create an object to represent a new post. We'll also stub out an empty `onSubmit` function that we'll implement later. 

We're not going to add authentication and file uploading until the next lesson, so we're going to hard code in some values for now when it comes to image URLs and author details. Add the following code to `CreateView.vue`

```vue
<script setup>
import { ref } from 'vue'

const form = ref({
  title: '',
  subtitle: '',
  content: '',
  imageUrl: 'https://picsum.photos/600/400', // TODO
  tags: [],
  publishDate: null,
  readTime: 0,
  authorId: 'some_author_id', // TODO
  authorAvatar: 'https://robohash.org/undequamanimi.png?size=50x50&set=set1', // TODO
  authorName: 'Luke Skywalker' // TODO
})

const onSubmit = () => {
  // TODO
}
</script>
```

For the template, we're going to again use some PrimeVue form components. Import the `InputText`, `Chips`, `TextArea` and `Button` components from PrimeVue and add the following to the template

```vue
<template>
  <div>
    <form @submit.prevent="onSubmit">
      <div class="flex flex-column mt-6">
        <InputText v-model="form.title" placeholder="Title" class="mb-2" />
        <InputText v-model="form.subtitle" placeholder="Subtitle" class="mb-2" />
        <Chips v-model="form.tags" placeholder="Tags" class="mb-2" />
        <Textarea v-model="form.content" auto-resize rows="30" class="mb-2" />
      </div>

      <Button type="submit">Publish</Button>
    </form>
  </div>
</template>
```

To implement the `onSubmit` function we'll have to do a few things. 

- We'll set `form.value.publishDate` to the current date. Firebase has a `Timestamp.now` function that we can import.
- We'll calculate the read time. According to a recent Google search, the average adult reads between 200 and 300 words per minute. So we're just going to divide the total words in the post by 250 and set that to the `form.value.readTime`
- Save the object to Firestore
- Redirect the user to the post's details page once the save is complete. Changing routes from our javascript code (as opposed to links in our template) is called **programmatic navigation**. To do this, we'll just need to import a function from vue-router.

```vue
<script setup>
import { Timestamp, addDoc } from 'firebase/firestore'
import Button from 'primevue/button'
import Chips from 'primevue/chips'
import InputText from 'primevue/inputtext'
import Textarea from 'primevue/textarea'
import { ref } from 'vue'
import { postsCollection } from '../firebase'
import { useRouter } from 'vue-router'

const form = ref({
  title: '',
  subtitle: '',
  content: '',
  imageUrl: 'https://picsum.photos/600/400', // TODO
  tags: [],
  publishDate: null,
  readTime: 0,
  authorId: 'some_author_id', // TODO
  authorAvatar: 'https://robohash.org/undequamanimi.png?size=50x50&set=set1', // TODO
  authorName: 'Luke Skywalker' // TODO
})

const router = useRouter()

const onSubmit = async () => {
  form.value.publishDate = Timestamp.now()

  const totalWords = form.value.content.split(' ').length
  const readTime = Math.floor(totalWords / 250)
  form.value.readTime = readTime

  const response = await addDoc(postsCollection, form.value)

  router.push(`/post/${response.id}`)
}
</script>
```

Notice the programmatic navigation on the last line of the `onSubmit` function. We got a reference to the router object above using the `useRouter` function, and that object has a method on it called `push` which use to navigate the user to the new post page.

## Creating the PostView

For our `PostView` component, we'll want to create a `post` variable and then use that ID in the URL route parameter to fetch the appropriate post. We'll also want to make that request inside the `onMounted` hook. Update the script section to the following

> PostView.vue

```vue
<script setup>
import { doc, getDoc } from 'firebase/firestore'
import { onMounted, ref } from 'vue'
import { useRoute } from 'vue-router'
import { postsCollection } from '../firebase'

const post = ref(null)
const route = useRoute()

onMounted(async () => {
  const postRef = doc(postsCollection, route.params.id)
  const snapshot = await getDoc(postRef)
  post.value = snapshot.data()
})
</script>
```

Finally, we're going to add the post's data to the template. There's no new features that we'll need for this view, so if you're coding along, I encourage you to try creating the template on your own. 

But if you do get stuck, here is one way you could do it

```vue
<template>
  <div v-if="post">
    <div
      class="w-full h-24rem bg-primary bg-cover bg-center bg-no-repeat"
      :style="{ backgroundImage: `url(${post.imageUrl})` }"
    ></div>
    <h1 class="mb-1">{{ post.title }}</h1>
    <p class="mt-1 text-gray-500 text-sm">{{ post.subtitle }}</p>
    <div class="flex align-items-center text-xs">
      <Avatar :image="post.authorAvatar" shape="circle" class="bg-gray-300 mb-2" />
      <span class="ml-2"><strong>Written by</strong> {{ post.authorName }}</span>
    </div>
    <p class="line-height-4">{{ post.content }}</p>
  </div>
</template>
```



