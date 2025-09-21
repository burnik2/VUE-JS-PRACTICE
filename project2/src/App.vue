<template>
  <img alt="Vue logo" src="./assets/logo.png">
  <HelloWorld msg="Welcome to Vue Training"/>
  <TrialOne/>
</template>

<script>
import HelloWorld from './components/HelloWorld.vue'
import TrialOne from './components/TrialOne.vue'

export default {
  name: 'App',
  components: {
    HelloWorld,
    TrialOne
  }
}
</script>

