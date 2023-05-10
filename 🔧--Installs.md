## Vue Devtools

Vue Devtools is a browser extension for inspecting and debugging Vue applications alongside your browser's normal devtools

Install for [Chrome](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en) or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)



## VS Code Setup

#### 1. Extensions
There are a number of visual studio code extensions and settings that will offer us a perfect development experience while working in Vue projects. Note: Some of these you may already have installed. If you do have any installed already, make sure they are enabled

- [Vue Language Features](https://marketplace.visualstudio.com/items?itemName=Vue.volar)
- [TypeScript Vue Plugin](https://marketplace.visualstudio.com/items?itemName=Vue.vscode-typescript-vue-plugin)
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- [Vue Snippets](https://marketplace.visualstudio.com/items?itemName=sdras.vue-vscode-snippets)

#### 2. User Settings (Optional)

These next items are a matter of taste, but are my personal recommendation. These can be managed in your VS Code User Settings. 

> **NOTE**: To manage your user settings, open up the command palette via `cmd + shift + p` on Mac or `ctrl + shift + p` on Windows 
> and type in "User Settings (JSON)" and click the option.

Add the following settings

```json
"editor.formatOnSave": true,
"editor.defaultFormatter": "esbenp.prettier-vscode",
"vue.autoInsert.dotValue": true,
"vue.splitEditors.icon": true,
"[javascript]": {
  "editor.insertSpaces": true,
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.organizeImports": true
  }
},
"[vue]": {
  "editor.insertSpaces": true,
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.organizeImports": true
  }
},
```



## Firebase Setup

We'll be using a service called firebase to deploy our projects and occasionally using their firestore database. To do this, you'll need a firebase account and the firebase CLI.

If you don't already have a firebase account you can create one by going to the [firebase website](https://firebase.google.com/) and sign in with Google.

Once you have an account you can install the firebase CLI globally via npm.

```
npm install -g firebase-tools
```

After the npm package finishes installing you can log in through the CLI by running the following command in your terminal

```
firebase login
```

This should open a browser window for you to log in. Once you do, you're all set.
