<script setup>
import { ref, reactive } from 'vue'

// ref example 
const count = ref(0)
function increment() {
  count.value += 2
}

// reactive example
const state = reactive({
  number: 1
})

function increaseNumber() {
  state.number++
}
</script>

<template>
  <h2>This is about Vue</h2>

  <div>
    <h1>Reactivity</h1>

    <p>
      In Vue, reactivity means Vue automatically keeps the UI in sync with your data.
    </p>

    <p>
      When you change a value (like a number, text, or object):
    </p>

    <p>Vue detects the change</p>
    <p>Then it updates the screen for you</p>

    <p>
      You don’t need to manually refresh or redraw anything.
    </p>
  </div>

  <div>
    <h1>ref()</h1>

    <p>
      ref() is used for single values like numbers, strings, or booleans.
    </p>

    <p>
      In JavaScript, you update a ref using <strong>.value</strong>.
    </p>

    <p>
      Example: When the button is clicked, the count increases by 2.
    </p>

    <h2>Multiples of two: {{ count }}</h2>
    <button @click="increment" class="increment-btn">Increment</button>
  </div>

  <div>
    <h1>reactive()</h1>

    <p>
      reactive() is used for objects and arrays.
    </p>

    <p>
      It makes all properties inside the object reactive.
    </p>

    <p>
      You do NOT use .value with reactive().
    </p>

    <p>
      Example: When the button is clicked, state.number increases by 1.
    </p>

    <h2>Number: {{ state.number }}</h2>
    <button @click="increaseNumber" class="increment-btn">Increase</button>
  </div>

  <div>
    <h1>Difference between ref() and reactive()</h1>

    <p>
      ref() is best for single values and uses .value in JavaScript.
    </p>

    <p>
      reactive() is best for objects and does not use .value.
    </p>
  </div>
</template>

<style scoped>
h2, p {
  color: #333;
  line-height: 1.6;
}

div {
  max-width: 600px;
  margin: 20px 0;
  padding: 20px;
  background: #f5f5f5;
  border-radius: 8px;
}

.increment-btn {
  background-color: #4CAF50;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.increment-btn:hover {
  background-color: #45a049;
}
</style>
