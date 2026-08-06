<template>

<form @submit.prevent="submit">

<input v-model="name" placeholder="Name" required>

<input v-model="email" placeholder="Email" required>

<input v-model="grade" placeholder="Grade" required>

<button>Add Student</button>

</form>

</template>

<script setup>

import { ref } from 'vue'

const emit=defineEmits(['add-student'])

const name=ref("")
const email=ref("")
const grade=ref("")

function submit(){

emit('add-student',{

name:name.value,
email:email.value,
grade:grade.value

})

name.value=""
email.value=""
grade.value=""

}

</script>
<style scoped>

form{

display:grid;

grid-template-columns:repeat(auto-fit,minmax(220px,1fr));

gap:18px;

margin-bottom:40px;

padding:30px;

border-radius:22px;

background:rgba(255,255,255,.08);

backdrop-filter:blur(20px);

border:1px solid rgba(255,255,255,.12);

}

input{

padding:16px;

border-radius:12px;

border:none;

outline:none;

font-size:15px;

background:#ffffff10;

color:white;

}

button{

background:linear-gradient(90deg,#06b6d4,#2563eb);

padding:16px;

border-radius:12px;

color:white;

font-size:17px;

font-weight:bold;

}

button:hover{

transform:scale(1.05);

}

</style>