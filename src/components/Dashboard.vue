<template>

<div>

<AddStudentForm
v-if="role==='Admin'"
@add-student="$emit('add-student',$event)"
/>

<StudentList
:students="students"
:role="role"
@remove-student="$emit('remove-student',$event)"
/>

</div>

</template>

<script setup>

import StudentList from './StudentList.vue'
import AddStudentForm from './AddStudentForm.vue'

defineProps({

students:Array,
role:String

})

defineEmits([
'add-student',
'remove-student'
])

</script>
<style scoped>

div{

display:flex;

flex-direction:column;

gap:20px;

}

</style>