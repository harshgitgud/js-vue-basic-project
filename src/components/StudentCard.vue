<template>
  <li class="student-card">
    <div>
      <h3>{{ student.name }}</h3>
      <p>{{ student.email }}</p>
    </div>

    <span>{{ student.grade }}</span>

    <button
      v-if="role === 'Admin'"
      @click="$emit('remove-student', student.id)"
    >
      Remove
    </button>
  </li>
</template>

<script setup>
defineProps({
  student: Object,
  role: String,
})

defineEmits(['remove-student'])
</script>

<style scoped>

.student-card{

display:flex;

justify-content:space-between;

align-items:center;

padding:20px;

margin:18px 0;

border-radius:18px;

background:rgba(255,255,255,.08);

backdrop-filter:blur(15px);

border:1px solid rgba(255,255,255,.15);

transition:.35s;

box-shadow:0 8px 30px rgba(0,0,0,.25);

}

.student-card:hover{

transform:translateY(-6px) scale(1.02);

background:rgba(255,255,255,.12);

}

.student-card h3{

font-size:22px;

margin-bottom:6px;

}

.student-card p{

opacity:.7;

}

span{

font-size:22px;

font-weight:bold;

color:#38bdf8;

}

button{

background:#ef4444;

padding:10px 18px;

border-radius:12px;

color:white;

}

button:hover{

background:#dc2626;

}

</style>