<template>
<h1>Data pass between parent and child</h1>
<!-- <ChildOne :msg="message" :data="item" :getdata="getdata"/> -->
 <li v-for="item in object" :key="item.name">
    <ChildOne :data="item" :getdata="getdata"/>
 </li>
 <h1>{{ Datafromchild }}</h1>
<ChildTwo :msg="getmsg"/>
</template>

<script>
import ChildOne from './ChildOne.vue'
import ChildTwo from './ChildTwo.vue'

export default {
    name: 'ParentOne',
    components: {
        ChildOne,
        ChildTwo
    },
    data() {
        return {
            message: 'Hello from parent',
            object: [{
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
            ],
            Datafromchild:''
        }
    },
    methods: {
        getdata(name) {
            alert(name)
        },
        
        getmsg(msg) {
            this.Datafromchild=msg

        }

    }
}
</script>

<style scoped>
</style>
