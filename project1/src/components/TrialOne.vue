<template>
    <h1>Basics of Vue(data function and methods)</h1>
    <h1>name:{{ name }}</h1>
    <h1>full name:{{ fullname().fname }}</h1>
    <h1>email:{{ mail("burnikdas@gmail.com") }}</h1>
</template>

<script>
export default {
    name: 'TrialOne',
    data() {
        return {
            name: "Burnik"
        }
    },
    methods: {
        fullname() {
            let fname = this.name + " Das";
            return { fname };

        },
        mail(email) {
            return email
        }
    }
}
</script>

<style scoped>
h1 {
    color: #f90d0d;
}
</style>