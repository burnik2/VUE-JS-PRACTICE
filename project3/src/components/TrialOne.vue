<template>
    <h1>Inputs in VUE and computed function</h1>
    <input type="text" placeholder="email"  v-model="email">
    <h4>{{ error1 }}</h4>
    <input type="password" placeholder="password"  v-on:input="input">
    <h4>{{ error2 }}</h4>
    <button v-on:click="getdata()">Input values</button>
    <h4>{{ mail }}</h4>
    <h4>{{ pass }}</h4>

    <h1>Select the completed technologies</h1>
    <label for="html">HTML</label>
    <input type="checkbox" name="Tech" id="html" value="HTML" v-model="Technologies">
    <label for="css">CSS</label>
    <input type="checkbox" name="Tech" id="css" value="CSS" v-model="Technologies">
    <label for="vue">VUE 3</label>
    <input type="checkbox" name="Tech" id="vue" value="VUE 3" v-model="Technologies">
    <label for="python">PYTHON</label>
    <input type="checkbox" name="Tech" id="python" value="PYTHON" v-model="Technologies">
    <label for="fastapi">FAST API</label>
    <input type="checkbox" name="Tech" id="fastapi" value="FAST API" v-model="Technologies">
    <h4>Technologies Known {{ Technologies }}</h4>

    <h1>Language</h1>
    <label for="english">English</label>
    <input type="radio" name="language" id="english" value="English" v-model="lang">
    <label for="hindi">Hindi</label>
    <input type="radio" name="language" id="hindi" value="Hindi" v-model="lang">
    <label for="bengali">Bengali</label>
    <input type="radio" name="language" id="bengali" value="Bengali" v-model="lang">
    <h4>Lnaguage Known {{ lang }}</h4>
</template>

<script>
export default {
    name: 'TrialOne',
    data() {
        return {
            email: '',
            password: '',
            pass: null,
            Technologies:[],
            lang:null
        }
    },
    computed:{
        error1(){
           if(this.email.length<10){
            return "email needs to be size more than 10"
           }
           else
           {
            return ""
           }
        },
        
        error2(){
           if(this.password.length<10){
            return "Password needs to be size more than 10"
           }
           else
           {
            return ""
           }
        }
    },
    methods: {
        getdata() {
            this.mail=this.email
            this.pass = this.password
        },
        input($event){
            // console.log($event)
            this.password=$event.target.value
        }
    }
}
</script>

<style scoped>
h1 {
    color: #f90d0d;
}
</style>