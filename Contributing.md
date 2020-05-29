## Branching Model

This repository follows the "[GitHub Flow](https://guides.github.com/introduction/flow/)" branching model. In short, all updates should be made through new feature branches in the form of `feature/name-of-new-feature`. After the feature is complete, changes should be pushed to this repository and a pull request should be made. Approved pull requests will be merged to `master`.

## Development Server

All commits/merges into the `master` branch will trigger deployment to our development server.

## Production Server

Creating a new release will trigger a deployment to the production server.

## Local Development

Before continuing, make sure that you have [yarn installed](https://yarnpkg.com/lang/en/docs/install/) on your system. If you're on MacOS with [homebrew](https://brew.sh/), it's as simple as running `brew install yarn` from your terminal.

### Run Development Server (Local)

```bash
# install dependencies
$ yarn

# serve with hot reload at localhost:3000
$ yarn run dev
```

## Important Packages & Tools Used

| Framework/Tool | Purpose |
| --- | --- |
| [Vue.js](https://vuejs.org/v2/guide/) | Underlying (base) framework |
| [Vuex Store](https://vuex.vuejs.org/) | State Management for Vue.js |
| [Vuetify](https://vuetifyjs.com/en/getting-started/quick-start) | Material Design Component Framework for Vue.js |
| [Nuxt](https://nuxtjs.org/guide) | SPA/SSR framework for Vue.js |
| [NuxtPWA](https://pwa.nuxtjs.org/) | Nuxt Module for Progressive Web Apps |