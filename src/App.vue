<template>

<div>

<h1>Student Directory</h1>

<button @click="toggleRole">

Viewing as {{loggedInRole}}

</button>

<Dashboard

:students="students"

:role="loggedInRole"

@add-student="addStudent"

@remove-student="removeStudent"

/>

</div>

</template>

<script setup>

import { ref } from 'vue'
import Dashboard from './components/Dashboard.vue'

const students=ref([

{id:1,name:"Aditi Rao",email:"aditi@gmail.com",grade:"A"},
{id:2,name:"Rohan Mehta",email:"rohan@gmail.com",grade:"B+"},
{id:3,name:"Sara Iyer",email:"sara@gmail.com",grade:"A-"},
{id:4,name:"Kabir Shah",email:"kabir@gmail.com",grade:"B"},
{id:5,name:"Neha Kapoor",email:"neha@gmail.com",grade:"A"}

])

const loggedInRole=ref("Admin")

function toggleRole(){

loggedInRole.value=
loggedInRole.value==="Admin"
?
"Student"
:
"Admin"

}

function addStudent(student){

students.value.push({

id:Date.now(),

...student

})

}

function removeStudent(id){

students.value=students.value.filter(s=>s.id!==id)

}

</script>
<style scoped>

button{

background:linear-gradient(90deg,#7c3aed,#2563eb);

padding:14px 30px;

border-radius:50px;

color:white;

font-size:16px;

font-weight:bold;

box-shadow:0 10px 25px rgba(99,102,241,.35);

margin-bottom:30px;

}

button:hover{

box-shadow:0 20px 35px rgba(99,102,241,.55);

}

</style>