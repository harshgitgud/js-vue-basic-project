<script setup>
import { ref, computed, watch } from 'vue'

// 1. Add a ref array of at least 5 items
const products = ref([
  { id: 1, name: 'Wireless Mouse', price: 29.99 },
  { id: 2, name: 'Mechanical Keyboard', price: 89.99 },
  { id: 3, name: 'Gaming Monitor', price: 249.99 },
  { id: 4, name: 'USB-C Cable', price: 12.99 },
  { id: 5, name: 'Noise Cancelling Headphones', price: 199.99 }
])

// 2. Add a search input text bound with v-model
const searchQuery = ref('')

// 3. Use computed() to create a filtered version of the list based on search text
const filteredProducts = computed(() => {
  return products.value.filter(product => 
    product.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
})

// 5. Add a watch() on the search input that logs to the console
watch(searchQuery, (newValue, oldValue) => {
  console.log(`Search query changed from "${oldValue}" to "${newValue}"`)
})
</script>

<template>
  <div class="container">
    <h2>Build Task: Search & Filter List</h2>

    <!-- 2. Search input bound with v-model -->
    <div class="search-box">
      <input 
        v-model="searchQuery" 
        type="text" 
        placeholder="Search products..." 
      />
    </div>

    <!-- 4. Render the filtered list with v-for + :key -->
    <ul v-if="filteredProducts.length > 0">
      <li v-for="product in filteredProducts" :key="product.id">
        <strong>{{ product.name }}</strong> - ${{ product.price }}
      </li>
    </ul>

    <!-- 6. Stretch goal: show "No results found" using v-if -->
    <p v-else class="no-results">
      No results found for "{{ searchQuery }}"
    </p>
  </div>
</template>

