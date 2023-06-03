![Vue Logo](https://github.com/AdamSheaffer/Vue-Workshop/blob/master/images/banner.jpg)

[![](https://img.shields.io/badge/router-navigation_guards-orange?logo=vue.js)](https://router.vuejs.org/guide/advanced/navigation-guards.html)
[![](https://img.shields.io/badge/router-query_params-orange?logo=vue.js)](https://router.vuejs.org/guide/essentials/dynamic-matching.html)

# Vue Router Part II

In this lesson we're going to finish our Scribble application. We'll be going over other router features such as how to keep users out of certain routes when they aren't authenticated, and how to leverage query params to create a better user experience. We're also going to bring in some more Firebase modules to help us with authentication and file uploading.

> Learning Objectives: By the end of this chapter you should know how to
>
> Add navigation guards to routes in your application
> Set and get query parameters in our URLs


## Setting up Firebase Auth

If you've never used Firebase authentication before, you're going to be pleasantly surprised by how easy it is to set up. We're also going to have users authenticate via their Google account since that even saves us the trouble of having to create our own login page. We'll need to turn on Google authentication in the Firebase website, and then add just a few lines of code in our app to get Firebase to start authenticating our users.

Go to the Firebase website and to your project's dashboard. Click the Authentication tab on the left, go to the Sign-in methods tab, click Add new provider, and enable Google authentication. 

Now back in your application code, go to the `firebase.js` file and add an import statement to bring in the `getAuth` method.

> firebase.js

```js
import { getAuth } from 'firebase/auth'
```

At the bottom of the file, export a reference to the auth module

```js
export const auth = getAuth(app)
```

Now we have to decide where we are going to keep the state of our user. User state can be considered global state, so adding it to a store would be a good idea since it'll be easily accessible to all of our views and components. Inside the `src` directory make a `stores` folder and add a file called `authStore.js`. Add the following code

```js
import { auth } from '../firebase'
import { signInWithPopup, signOut, GoogleAuthProvider } from 'firebase/auth'
import { ref } from 'vue'

export const user = ref(null)

export const login = () => signInWithPopup(auth, new GoogleAuthProvider())
export const logout = () => signOut(auth)
```

We're exporting our user state object along with functions for logging in and out. Next let's add login and logout buttons to our `App.vue` component and attach them to the functions we just created. Import the `user` object and the `login` and `logout` functions into `App.vue` and update the header section in the template to the follow

```vue
<header>
  <div class="flex justify-content-end">
    <Button v-if="user" outlined size="small" label="Logout" @click="logout" />
    <Button v-else outlined size="small" label="Login" @click="login" />
  </div>
  <h1 id="brand" class="text-center text-6xl text-primary mb-2">Scribble</h1>
</header>
```

If you click the Login button you should get a Google popup asking you to authenticate

> **NOTE**: Make sure your application is running on `localhost` and not `127.0.0.1` or you will get an error about an unauthorized domain

You'll notice that once you log in, we don't see the Logout button. And if you were to insect `App.vue` in the Vue Devtools you'll see that the `user` object is still `null`. This is because we're never actually ever setting the `user` state to anything. 

The best way to do this in Firebase is to use a function that they provide called `onAuthStateChanged`. This takes a callback function that will fire any time the user logs in or logs out. You could call this from anywhere, but I personally like to set this up inside `main.js` (for reasons we'll get into later). Update `main.js` to include the following imports, and then call the `onAuthStateChanged` function at the bottom.

```js
// ....imports
import { auth } from './firebase'
import { onAuthStateChanged } from 'firebase/auth'
import { user } from './stores/authStore'

// ...

onAuthStateChanged(auth, (firebaseUser) => {
  user.value = firebaseUser
})
```

You should now be able to successfully log in and log out and have the button toggle as you do. You might want to also add a `console.log` inside the `onAuthStateChanged` function too so you can see what type of user object we get back from Firebase. The properties on this object that we'll want to have handy are the user's `uid`, `displayName`, and `photoURL`

It would be nice to have a little message next to the Logout button that would say something like "Hi {username}!". The displayName that Google provides us with is quite likely the user's full name. Personally I think it's a little heavy handed to show someone's full name in a message like this, so we're going to create a hacky little username just by grabbing the first word/name off that `displayName` property. 

This is an excellent case for a `computed` property. Inside the `authStore.js` file import the `computed` function from vue and export the following

```js
export const username = computed(() => {
  if (!user.value) return null;
  
  return user.value.displayName.split(' ')[0]
})
```

Now you can import the `username` variable into `App.vue` and use it in the header like this

```vue
<header>
  <div class="flex justify-content-end align-items-center">
    <div v-if="user" class="mr-2 text-primary">Hi {{ username }}!</div>
    <Button v-if="user" outlined size="small" label="Logout" @click="logout" />
    <Button v-else outlined size="small" label="Login" @click="login" />
  </div>
  <h1 id="brand" class="text-center text-6xl text-primary mb-2">Scribble</h1>
</header>
```

## Adding navigation guards

If you recall, we had to hardcode a few things in our Create form since we didn't have a user object. We're now able to add those things, but before we do, it probably makes sense to make sure that a user needs to be authenticated before they can navigate to the Create view. 

Vue Router let's us easily create **navigation guards**. We can run some logic before a user enters a route and conditionally re-route them somewhere else. For our use case, when a user navigates to `/create`, we're going to check if they are logged in. If they're not we'll redirect them to the Not Found view.

Inside `router/index.js`, import the `user` object from the authStore. Then add the following to the CreateView route

```js
{
  path: '/create',
  component: () => import('../views/CreateView.vue'),
  beforeEnter: () => {
    if (!user.value) {
      return '/not-found'
    } else {
      return true
    }
  }
},
```

The `beforeEnter` method here is what's called a **router hook**. We're "hooking" into the event that happens right before a user enters a route. If this function returns `true` it means that navigation can happen normally. It can also return the path of another route and the user will be redirected there.

> **NOTE:** We're defining a rule specific to this route, but it's also likely in the future that you'll want to handle logic before all route changes. Vue router also has [global route guards](https://router.vuejs.org/guide/advanced/meta.html) that are sometimes handy, especially when combined with [route meta fields](https://router.vuejs.org/guide/advanced/meta.html) 

Now that we're preventing users from navigating to the Create view before their authenticated, it doesn't make sense to always be showing the "CREATE" link in the nav section. Let's add a `v-if` onto that and hide it if there is no user in the authStore

> App.vue

```vue
<nav class="flex justify-content-center">
  <RouterLink class="text-primary no-underline" to="/">EXPLORE</RouterLink>
  <div v-if="user" class="mx-2">|</div>
  <RouterLink v-if="user" class="text-primary no-underline" to="/create">CREATE</RouterLink>
</nav>
```

## Updating the Create form with user info

We can now go back to the Create view and add in the author information that we get from the user

```vue

// ...
import { user, username } from '../stores/authStore'

const form = ref({
  title: '',
  subtitle: '',
  content: '',
  imageUrl: 'https://picsum.photos/600/400', // TODO
  tags: [],
  publishDate: null,
  readTime: 0,
  authorId: user.value.uid, 
  authorAvatar: user.value.photoURL,
  authorName: username.value
})

// ...
```

Creating a new post now should credit the current user as the author

## Adding a search bar

We're going to add a quick and easy search bar on our Home page that will just do some simple client-side filtering. Inside the `HomeView` component add the following code to the script section (**NOTE:** you'll need to import the `computed` function)

```vue
const inputValue = ref('')
const searchTerm = ref('')

const search = () => {
  searchTerm.value = inputValue.value
}

const filteredPosts = computed(() => {
  return allPosts.value.filter((p) => p.title.includes(searchTerm.value))
})
```

You might be wondering why we have 2 variables that represent the same thing, but we'll get to that. Focus first on the fact that we have a variable called `inputValue` that we are eventually going to bind to a text input element, and that we have a new computed property called `filteredPosts` that is filtering the list of all posts based on whether the title matches a search term. In the next step, we're going to switch our `v-for` in the template from iterating over `allPosts` to just iterating over the `filteredPosts`.

Update the component's template to the following

```vue
<template>
  <div class="flex flex-column align-items-center mt-6">
    <form @submit.prevent="search" class="p-inputgroup flex-1 mb w-25rem mb-4">
      <InputText v-model="inputValue" placeholder="Search by title..." />
      <Button type="submit" icon="pi pi-search" class="px-4" />
    </form>
    <PostPreviewCard v-for="post in filteredPosts" :key="post.id" :post="post" class="mb-4" />
  </div>
</template>
```

As mentioned, we're binding `inputValue` to a text field and iterating over the filtered list instead of the entire list. It is hopefully more clear now why we have the 2 separate variables for `inputValue` and `searchTerm`. We want to wait until the user submits the filter form (either by hitting the `Enter` key or by clicking the icon with the magnifying glass) before the search takes effect. You can see what I mean if you switch `filteredPosts` to use `inputValue` instead of `searchTerm` and try typing in the search field--it filters as you type and feels a little jumpy. 

## Using query params

Try this out: enter a value in the search bar to search for a specific post and click the "Read Article" button to go to the post's details page. Then click your browser's back button. Notice that you've lost your search term and your filtered items. Imagine how frustrating it would be if every time you were on a site and you went from a list view to a details view and then hit "back", you ended up back at the beginning of the list. We can definitely create a much better UX for our users and to do this, we can use **query strings**. If you've never used query strings before, I'm sure you've at least noticed them in the URLs on websites you visit. They are the part after the URL's path that start with a `?` followed by some key-value pairs. Go onto Netflix, Amazon, or Google and start typing into search bars and you'll start to see them popping up in your URLs. We're going to do the same thing with our Home page.

We'll break this up into 2 steps:

1. Setting the query string in the URL when the user searches
2. Reading the query string when the Home page mounts and initializing `inputValue` and `searchTerm` to its value

To set the query string, we'll once again import the router object via the `useRouter` function, and then use it's `replace` method when we handle the search

> HomeView.vue

```vue
// ...
import { useRouter } from 'vue-router'

// ...

const router = useRouter()

const search = () => {
  searchTerm.value = inputValue.value
  router.replace({
    query: { q: searchTerm.value }
  })
}
```

If you try running the search now you'll notice that what you type in the input field now appears as a query string in your URL. Here's how we'll use this to our advantage. Update your import from vue-router to also include the `useRoute` function

```js
import { useRoute, useRouter } from 'vue-router'
```

Now update your `inputValue` and `searchTerm` initializations to look like this

```js
const route = useRoute()
const inputValue = ref(route.query?.q || '')
const searchTerm = ref(route.query?.q || '')
```

What we're doing here is initializing these values to whatever is in the URL query string. If there isn't anything in the query string, just initialize it to an empty string.

Your search term and filtered results should now be able to survive a page reload as well as navigation using the browser back button.

## File uploading

We want users to be able to select their own images for their posts, so we're going to add an upload feature using Firebase Storage. The first thing we'll have to do is enable the Storage module inside the Firebase website. On the left sidebar of the site, navigate to Storage and click the button to enable it. Back in our code let's add a reference to the storage module inside `firebase.js`

> firebase.js

```js
...// 
import { getStorage } from 'firebase/storage'

// ...

export const storage = getStorage(app)
```

Now we're set up to be able to use Firebase storage from our Create form. Here will be the steps we'll take:

1. Add a [FileUpload](https://primevue.org/fileupload/) component from PrimeVue to our form
2. Create a `ref` variable for the raw file
3. When the user submits the form, create a unique name for the file and save it to Firebase storage
4. Get the new URL of the file
5. Set `formData.imageUrl` to the image's URL and save the form as normal

Maybe this sounds like a lot of work, but this should actually be pretty easy. Start by importing all the things we'll need into `CreateView.vue`

```js
import { postsCollection, storage } from '../firebase'
import FileUpload from 'primevue/fileupload'
import { ref as getStorageRef, uploadBytes, getDownloadURL } from 'firebase/storage'
```

**NOTE:** We're going to use a function from the `firebase/storage` package that's named `ref`, but we're already using another function named `ref` from Vue. To avoid this naming collision, we're using the `as` keyword in the import statement from `firebase/storage` and we'll just refer to this function as `getStorageRef`

#### Adding the PrimeVue FileUpload component

If you haven't already, take a moment and look at the docs for the PrimeVue FileUpload component. It's a very flexible component so we'll have to supply it the correct props to have it behave in the way we want. Add the component with these options right below the `<Chips>` component in the template

```vue
<FileUpload
  custom-upload
  accept="image/*"
  :max-file-size="1_000_000"
  choose-label="Choose Image"
  mode="basic"
  class="mb-2"
  @select="onFileSelect"
/>
```

#### Creating and updating a new state variable

As you can see from the FileUpload documentation the `@select` event is what gets raised when a user picks a file. We're binding a `onFileSelect` function to that event, but we haven't created that yet. Let's do that now and let's start just by logging to the console so we can see what we're working with. Add this function to the script

```js
const onFileSelect = (event) => {
  console.log(event)
}
```

Try adding a file on the Create screen now and inspect the object in your console. Notice that the object that's logged has a property on it called `files` which is an array with a single File in it. This is the object we're after. Knowing this, we can now update our function so that it saves this file to a new `ref` variable we'll create. Make the following updates

```js
const image = ref(null)

const onFileSelect = (event) => {
  image.value = event.files[0]
}
```

#### Saving the file to Firebase Storage and getting the URL

We'll need to come up with a name for each file. The `image` object will already have a `name` property on it, but we need to guarantee that all the files we save will have unique names so they don't ever overwrite each other. Personally when I need a quick and dirty way to generate a unique ID, I like to go with using `Date.now()`. If you're not familiar with this function, it returns the number of milliseconds that have currently elapsed since Jan 1 1970. So unless 2 users are uploading images in the same millisecond, this is a decent enough solution for now. Add this to the beginning of the `onSubmit` function

```js
const onSubmit = async () => {
  if (image.value) {
    const originalFilename = image.value.name
    const fileExtension = originalFilename.split('.').pop()
    const newFileName = `${Date.now()}.${fileExtension}`

    // TODO: Upload file
  }

  // ...
}
```

Inside the `if` block here we're taking the original filename so that we can pull out the original file extension (png, jpg, etc.), then combining `Date.now()` with the file extension. The result is a filename that looks something like `1685315944771.jpg`

The final steps are just to actually upload the file to Firebase and save the URL of it's new location to `form.imageUrl`. Update that previous `if` block to include the following

```js
const onSubmit = async () => {
  if (image.value) {
    const originalFilename = image.value.name
    const fileExtension = originalFilename.split('.').pop()
    const newFileName = `${Date.now()}.${fileExtension}`

    // This is a reference to where in Firebase this particular file will be stored
    const imageRef = getStorageRef(storage, newFileName)
    await uploadBytes(imageRef, image.value)
    const newImageUrl = await getDownloadURL(imageRef)

    form.value.imageUrl = newImageUrl
  }

  // ...
}
```

You're Create form should now be fully handling image uploads. Try it out!


## Final bug fix

Our app still has one small bug and maybe you've noticed it before now. If an authenticated user is on the Create view and the page reloads, they are actually redirected to the 404 page as if they weren't actually logged in. 

The reason for this is that when Firebase checks for the current user, that process is asynchronous. So in the brief moment when Firebase hasn't retrieved the logged in user yet, our navigation guard kicks in and sees that the `user` object is still empty and assumes we should redirect to the 404 page. I run into this "gotcha" on all my Firebase projects, and this has been my go-to solution. Update `main.js` so that the initialization of the Vue app doesn't occur until after Firebase has been able check the initial auth state of the user.

```js
let initialAuthStateChecked = false
onAuthStateChanged(auth, (firebaseUser) => {
  const app = createApp(App)
  app.use(router)
  app.use(PrimeVue)

  user.value = firebaseUser
  if (!initialAuthStateChecked) {
    initialAuthStateChecked = true
    app.mount('#app')
  }
})
```

This code just moves functions that we're previously called outside of the `onAuthStateChanged` function to the inside of it, and makes sure they are only called once.

Try refreshing the page while on the Create view again to confirm that you are no longer redirected to the 404 page

