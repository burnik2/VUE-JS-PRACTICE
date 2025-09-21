<template>
  <HelloWorld msg="Welcome to Vue Training"/>
  <ParentOne/>
</template>

<script>
import HelloWorld from './components/HelloWorld.vue'
import ParentOne from './components/ParentOne.vue'

export default {
  name: 'App',
  components: {
    HelloWorld,
    ParentOne
  }
}
</script>

