<template>
    <h1 v-on:mouseover="count++">Message using two way binding : {{ msg }}</h1>
    <button v-on:click="getdata1('Button single clicked')" v-on:dblclick="getdata1('Button double clicked')">Button</button>
    <h1>{{ change }}</h1>
    <h1>Mouse hovered over message : {{ count }}</h1>
    <input type="text" v-model="msg" size="50">
</template>

<script>
export default {
    name: 'TrialOne',
    data() {
        return {
            change: "clicks check",
            count:0,
            msg :"Events and Two Way Binding in Vue"
        }
    },
    methods: {
        getdata1(data){
            this.change=data
        }
    }
}
</script>

<style scoped>
h1 {
    color: #f90d0d;
}
</style>