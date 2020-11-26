[https://www.youtube.com/watch?v=Wy9q22isx3U&ab_channel=TraversyMedia](https://www.youtube.com/watch?v=Wy9q22isx3U&ab_channel=TraversyMedia)

Vue is a progressive en performant Javascript framework used for building user interfaces and front-end applications

## Why use vue?

- Makes creating UIs and front-end apps much easier
- Less of a learning curve than other frameworks
- Extremely fast and lightweight
- Build powerful SPA apps
- Virtual DOM
- Growing in the industry

## What you should know before learning vue

- JavaScript fundamentals (object, arrays, conditionals, etc)
- ES6 module syntax
- High Order Array Methods (forEach, map, filter)
- Arrow functions
- Fetch API & Promises

## Reusable components

### Anatomy of a component

Output

```jsx
<template>
	<div class='user'>
		<h1>{{ user.name}}</h1>
	</div>
</template>
```
Functionality

```jsx
<script>
export default {
	name: 'User',
		data() {
			return{
				user:{ name:'Naomi'}
			}
		}
	}
</script>
```
Style
```jsx
<style scoped>
	h1{
		font-size: 2rem;
	}
</style>
```

## Vue-CLI 3

CLI = Command Line Interface

- Awesome tool for generating and building Vue apps
- Features include Babel, TypeScript, ESLint, PostCSS & more
- Includes dev server with hot reload
- Includes Vue UI tool to manage your app in a graphical interface

## Veux for state management

- Used to manage application level state (similar to Redux, Flux, etc)
- Servers as a central store for all components
- Uses actions to update global stage and send down to components
- Used in larger applications

Vue is a single page application framework, SPA. It loads one file `index.html` and the `<div id="app"></div>` is the placeholder for our vue application.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,initial-scale=1.0">
    <link rel="icon" href="<%= BASE_URL %>favicon.ico">
    <title><%= htmlWebpackPlugin.options.title %></title>
  </head>
  <body>
    <noscript>
      <strong>We're sorry but <%= htmlWebpackPlugin.options.title %> doesn't work properly without JavaScript enabled. Please enable it to continue.</strong>
    </noscript>
    <div id="app"></div>
    <!-- built files will be auto injected -->
  </body>
</html>
```

 `main.js` is the entry point to vue. Importing vue and app. And then it creates a new Vue instance and we are rendering the app component inside the element with the id of app. 

```jsx
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

components are embedded like HTML tags and we import the HelloWorld component. You have to define what component you are using. You can pass a `props`. 

```html
<template>
  <img alt="Vue logo" src="./assets/logo.png">
  <HelloWorld msg="Welcome to Your Vue.js App"/>
</template>

<script>
import HelloWorld from './components/HelloWorld.vue'

export default {
  name: 'App',
  components: {
    HelloWorld
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
```

## Probleem mark-complete

Tijdens het volgen van de tutorial kreeg ik de error: `Unexpected mutation of "todo" prop vue/no-mutating-props`. Dit is de code waarvan ik deze error kreeg:

```html
<!-- TodoItem.vue -->
<template>
    <!-- binding a class on a condition if todo.completed is true, if todo.completed is true add the class is-complete -->
    <div class="todo-item" v-bind:class="{'is-complete':todo.completed}">
        <p>
		<input type="checkbox"  v-on:change="markComplete">            
		{{todo.title}}
        </p>
    </div>
</template>

<script>
export default {
    name: "TodoItem",
    props: ["todo"],
    methods: {
        markComplete() {
		this.todo.completed = !this.todo.completed;
        }
    }
}
</script>
```

In de comments stond dat ik de zelfde methode kan gebruiken als bij het verwijderen van een todo. Hieronder de code van het verwijderen van een todo.

```html
<!-- TodoItem.vue -->
<template>
    <!-- binding a class on a condition if todo.completed is true, if todo.completed is true add the class is-complete -->
    <div class="todo-item" v-bind:class="{'is-complete':todo.completed}">
        <p>
		<input type="checkbox"  v-on:change="markComplete">            
		{{todo.title}}
		<button @click="$emit('del-todo', todo.id)" class="del">x</button>
        </p>
    </div>
</template>

```

```html
<!-- Todos.vue -->

<TodoItem v-bind:todo="todo" v-on:del-todo="$emit('del-todo', todo.id)" />
```

```html
<!-- App.vue -->
<Todos v-bind:todos="todos" v-on:del-todo="deleteTodo"  />

<script>
import Todos from './components/Todos';

export default {
<!-- code -->
methods: {
    deleteTodo(id) {
      this.todos = this.todos.filter(todo => todo.id !== id);
    }
}
</script>
```

Toen ik dit probeerde deed het eigenlijk het zelfde als verwijderen van de todo in plaats van hem doorstrepen. Ik kreeg van Laurens toen deze link: [https://stackoverflow.com/questions/63688517/error-unexpected-mutation-of-todo-prop-in-vue-js-im-using-vue3](https://stackoverflow.com/questions/63688517/error-unexpected-mutation-of-todo-prop-in-vue-js-im-using-vue3) 

Het probleem is dat je geen prop in een component kan veranderen, ze zijn bedoelt om alleen door de parent in te sluiten. Dus de oplossing is om props in todos data te stoppen.

```html
<template>
    <!-- binding a class on a condition if todo.completed is true, if todo.completed is true add the class is-complete -->
    <div class="todo-item" v-bind:class="{'is-complete':todo.completed}">
        <p>
            <input type="checkbox"  v-on:change="markComplete(todo.completed)"  > <!-- v-on which is used to change an event v-bind:checked="todo.completed"-->
            {{todo.title}}
        </p>
    </div>
</template>

<script>
export default {
    name: "TodoItem",
    props: ["todo"],
    data(){
        return{
            todos: this.todo
        }
    },
    methods: {
        markComplete(isComplete) {
            this.todos.completed =! isComplete
        }
    }
}
</script>
```

De live demo kun je hier bekijken: [https://wailingnaomi.github.io/frontend-applications/](https://wailingnaomi.github.io/frontend-applications/)