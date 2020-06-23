# Developer Cheat Sheet

Since I can never remember the commands or API calls for this piece of software, I've added this cheat sheet to the source code. I hope it's helpful. - @bdaley

## API

### Vuex Store

The examples below assume a Vuex module named `auth.js`

#### State: Access State of a module

```js
this.$store.state.auth
```

#### Getters: Use a Module Getter

```js
this.$store.state.auth
```

#### Mutations: Alter the State of a Module

_Important: Mutations should never be async_

```js
this.$store.commit('auth/nameOfMethod', optionalParam)
```

#### Actions: Arbitrary, but related, methods

_Important: Actions can be async._

```js
this.$store.dispatch('auth/nameofMethod', optionalParam)
```

### Toasts
[Full Documentation](https://github.com/shakee93/vue-toasted)

#### Show
```js
this.$toasted.show('Yay!', {options})
```
#### Success
```js
this.$toasted.success('Yay!', {options})
```
#### Info
```js
this.$toasted.info('Yay!', {options})
```
#### Error
```js
this.$toasted.error('Yay!', {options})
```

## CLI

### E2E Testing

#### Run all tests

```bash
yarn run tests
```

#### Run specific test

```bash
yarn run nightwatch tests/name.of.test.js
```