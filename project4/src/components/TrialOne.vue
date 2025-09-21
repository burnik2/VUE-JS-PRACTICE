<template>
<h1>Conditionals(If-Else,for loop) and class binding</h1>
<!-- <h3 v-if="show">If condition</h3>
    <h3 v-else>Else Condition</h3>
    <button v-on:click="show = !show">Toggle</button>
    <br>
    <br>
    <h3 v-if="show1">HTML</h3>
    <h3 v-if="show1">CSS</h3>
    <h3 v-if="show1">VUE 3</h3>
    <h3 v-if="show1">FAST API</h3>
    <button v-on:click="show_hide()">{{ Toggle }}</button> -->

<!-- <div v-for="number in numbers" :key="number" :class="getclass(number)"> -->
<div v-for="number in numbers" :key="number" :class="{blue:state(number),red:!state(number)}">
    {{number}}
</div>
<br>
<br>
<ul>
    <li v-for="item in user" :key="item.email">
        name is {{ item.name }} and email is {{ item.email }}
    </li>
</ul>
</template>

<script>
export default {
    name: 'TrialOne',
    data() {
        return {
            show: true,
            show1: true,
            Toggle: 'Hide',
            numbers: [1, 2, 3, 4, 5, 6, 7, 8, 9],
            user: [{
                    name: 'Burnik',
                    email: 'burnikd@ami.com'
                },
                {
                    name: 'Ronith',
                    email: 'ronithg@ami.com'
                },
                {
                    name: 'Avilash',
                    email: 'avilashs@ami.com'
                }
            ]
        }
    },
    methods: {
        show_hide() {
            if (this.Toggle == 'Show') {
                this.Toggle = 'Hide'
            } else {
                this.Toggle = 'Show'
            }
            this.show1 = !this.show1
        },
        // getclass(num) {
        //     if (num % 2 == 0) {
        //         return 'blue'
        //     } else {
        //         return 'red'
        //     }
        // }

        state(num) {
            return num % 2 == 0 ? true : false
        }
    }

}
</script>

<style scoped>
h1 {
    color: #f90d0d;
}

.red {
    color: red;
}

.blue {
    color: blue;
}
</style>
