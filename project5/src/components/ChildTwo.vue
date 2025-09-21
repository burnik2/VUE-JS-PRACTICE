<template>
    <h1>Passing data from child to parent</h1>
    <button v-on:click="msg('Hii from Child printing in Parent')">Message From Child</button>
</template>
<script>
export default
{
    name:'ChildTwo',
    props:{
        msg:Function
    }
}
</script>