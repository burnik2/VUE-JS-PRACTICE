<template>
<!-- <h1>Child Component</h1> -->
<!-- <h4>{{msg}}</h4> -->
<!-- <h1>Reusing child</h1> -->
<div class="namecard">
    <h4>{{ data.name}}</h4>
    <h4>{{ data.email}}</h4>
    <button v-on:click="getdata(data.name)">Alert Name</button>
</div>
</template>

<script>
export default {
    name: 'ChildOne',
    props: {
        // msg: String,
        getdata: Function,
        data: Object
    }
}
</script>

<style>
    .namecard{
        background-color: aquamarine;
        margin-bottom: 20px;
        padding: 10px;
        border-bottom: 1px solid;
        color: blueviolet;
        width: auto;
    }
</style>
