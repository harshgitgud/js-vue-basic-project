<template>
  <div>

    <input
      v-model="searchQuery"
      placeholder="Search..."
    />

    <StudentCard
      v-for="student in filteredStudents"
      :key="student.id"
      :student="student"
      :role="role"
      @remove-student="$emit('remove-student',$event)"
    />

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import StudentCard from './StudentCard.vue'

const props = defineProps({
  students:Array,
  role:String
})

defineEmits(['remove-student'])

const searchQuery=ref("")

const filteredStudents=computed(()=>{

return props.students.filter(student=>
student.name.toLowerCase().includes(searchQuery.value.toLowerCase())||
student.grade.toLowerCase().includes(searchQuery.value.toLowerCase())

)

})
</script>
<style scoped>

input{

width:100%;

padding:18px;

margin-bottom:25px;

border-radius:16px;

border:none;

outline:none;

font-size:16px;

background:rgba(255,255,255,.08);

backdrop-filter:blur(10px);

color:white;

border:1px solid rgba(255,255,255,.12);

}

input::placeholder{

color:#cbd5e1;

}

</style>