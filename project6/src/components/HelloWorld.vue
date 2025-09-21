<template>
<!-- <input type="text" ref="input"> -->
 {{ error }}
 <br>
<label>Email: </label>
<input type="text" placeholder="Enter Email" v-model="form.email">
<br><br>
<label>Password: </label>
<input type="Password" placeholder="Enter Password" v-model="form.password">
<br><br>
<h4>Gender</h4>
<label for="Male">Male</label>
<input type="radio" value="Male" name="gender" v-model="form.gender" id="Male">
<br>
<label for="Female">Female</label>
<input type="radio" value="Female" name="gender" v-model="form.gender" id="Female">
<br>
<label for="Others">Others</label>
<input type="radio" value="Others" name="gender" v-model="form.gender" id="Others">
<br><br>
<h4>Country</h4>
<select name="Country" v-model="form.country">
    <option value="India">India</option>
    <option value="China">China</option>
    <option value="USA">USA</option>
    <option value="Taiwan">Taiwan</option>
</select>
<br><br>
<h4>Technologies</h4>
<label for="VueJs3">VueJs 3</label>
<input type="checkbox" value="VueJs3"  v-model="form.technologies" id="VueJs3">
<br>
<label for="FastAPI">FastAPI</label>
<input type="checkbox" value="FastAPI"  v-model="form.technologies" id="FastAPI">
<br>
<label for="AWS">AWS</label>
<input type="checkbox" value="AWS"  v-model="form.technologies" id="AWS">


<br><br>
<button v-on:click="getdata">Submit Data</button>
</template>

<script>
export default {
    name: 'HelloWorld',
    data() {
        return {
            form: {
                email: '',
                password: '',
                gender: '',
                country: '',
                technologies:[]
            },
            error:[],
            
        }
    },
    methods: {
        getdata() {
          this.error=[]
          for (let item in this.form){
          if(this.form[item]===''||this.form[item].length===0){
            this.error.push(item)
          }
        }
        if(this.error.length===0){
          alert("Data Submitted")
        }
          console.warn(this.form)
          console.warn(this.error)
        }
    }
    // methods:{
    //   getdata(){
    //     this.$refs.input.focus();
    //     let val=this.$refs.input.value;
    //     alert(val);
    //     this.$refs.input.style.color="orange";
    //   }
    // }
}
</script>
