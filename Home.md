## Branching Model
This repository follows the "[git flow](https://nvie.com/posts/a-successful-git-branching-model/)" branching model. In short, `develop` contains the staging branch while `master` contains the production branch. Commits to `develop` and `master` will trigger automated deployments to their respective environments. Features, releases, and hot-fixes are [branched and merged accordingly](https://nvie.com/files/Git-branching-model.pdf).

## Local Development
Before continuing, make sure that you have [yarn installed](https://yarnpkg.com/lang/en/docs/install/) on your system. If you're on MacOS with [homebrew](https://brew.sh/), it's as simple as running `brew install yarn` from your terminal.

### Run Development Server (Local)
``` bash
# install dependencies
$ yarn

# serve with hot reload at localhost:3000
$ yarn run dev
```

### Run a Production Instance
```bash
$ yarn run build
$ yarn start
```

### Generate Static Project (no SSR)
```bash
# generate static project
$ yarn run generate
```

## Important Packages & Tools Used
| Framework/Tool | Purpose |
|---|---|
| [Vue.js](https://vuejs.org/v2/guide/) | Underlying (base) framework  | 
| [Vuex Store](https://vuex.vuejs.org/) | State Management for Vue.js | 
| [Axios](https://github.com/axios/axios#axios) | Promise-based HTTP Client |
| [Vuetify](https://vuetifyjs.com/en/getting-started/quick-start) | Material Design Component Framework for Vue.js |
| [Nuxt](https://nuxtjs.org/guide) | SPA/SSR framework for Vue.js |
| [NuxtPWA](https://pwa.nuxtjs.org/) | Nuxt Module for Progressive Web Apps | 
| [NuxtAuth](https://auth.nuxtjs.org/) | Nuxt Module for JSON Web Tokens (JWT) & Social Providers | 
| [NuxtAxios](https://axios.nuxtjs.org/) | Nuxt Module for Axios (Promise-based HTTP Client) |
