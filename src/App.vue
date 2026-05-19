<script setup>
import { ref, reactive, computed } from 'vue';

// Primitive values
const productName = ref('White Bread')
const price = ref(60)
const isAvailable = ref(true)
const quantity = ref(0)

// To change a ref in JavaScript, use .value
function increasePrice() {
  price.value = price.value + 10
  // price is now 70, and the template updates automatically
}

///increasePrice() // Call the function to increase the price on the way to the template

// ref also works with objects and arrays
const product = ref({
  name: 'White Bread',
  price: 60,
  category: 'bread'
})
 product.value.price = 70 // Update the price in the product object

// reactive() for objects — no .value needed anywhere
const ingredient = reactive({
  name: 'Wheat Flour',
  currentStock: 50,
  reorderLevel: 20,
  unit: 'kg'
})

// Modify directly — no .value
function deductStock(amount) {
  ingredient.currentStock -= amount
}

// reactive() for arrays
const products = reactive([
  { id: 1, name: 'White Bread', price: 60, category: 'bread' },
  { id: 2, name: 'Chocolate Cake', price: 350, category: 'cake' },
  { id: 3, name: 'Mandazi', price: 10, category: 'bun' },
  { id: 4, name: 'Meat Pie', price: 80, category: 'pastry' },
  { id: 5, name: 'Croissant', price: 120, category: 'pastry' }
])

const searchQuerry = ref('')
const selectedCategory = ref('')

function addProduct(product) {
  products.push(product)
}

function add(num1, num2) {
  return num1 + num2
}
const module = (num1, num2) => num1 + num2

add(5, 10) // returns 15
// COMPUTED: filter products based on search query and selected category
const filteredProducts = computed(() => {
  return products.filter(product => {
    const matchesSearch = product.name.toLowerCase().includes(searchQuerry.value.toLowerCase())
    const matchesCategory = selectedCategory.value ? product.category === selectedCategory.value : true
    return matchesSearch && matchesCategory
  })
})

// COMPUTED: count of filtered results
const resultCount = computed(() => filteredProducts.value.length)

// BAKERY EXAMPLE: ingredient stock status
const currentStock = ref(8)
const reorderLevel = ref(10)

const stockStatus = computed(() => {
  if (currentStock.value <= 0) return 'empty'
  if (currentStock.value < reorderLevel.value) return 'danger'
  if (currentStock.value < reorderLevel.value * 2) return 'warning'
  return 'healthy'
})

// BAKERY EXAMPLE: batch yield rate
const plannedQuantity = ref(50)
const actualQuantity = ref(47)

const yieldRate = computed(() => {
  if (plannedQuantity.value === 0) return 0
  return Math.round((actualQuantity.value / plannedQuantity.value) * 100)
})

const yieldWarning = computed(() => yieldRate.value < 80)

</script>

<template>
   
  <div style="padding: 2rem;">
  <h1>Vue.js Fundamentals</h1>
    <p>This is our learning project. We'll build bakery features here.</p>

    <input v-model="searchQuerry" placeholder="Search products..." />
      <select v-model="selectedCategory">
        <option value="all">All categories</option>
        <option value="bread">Bread</option>
        <option value="cake">Cake</option>
        <option value="pastry">Pastry</option>
      </select>

      <p>Showing {{ resultCount }} of {{ products.length }} products</p>

      <!-- Use filtered list, not the original -->
      <div v-for="product in filteredProducts" :key="product.id">
        <p>{{ product.name }} — KES {{ product.price }}</p>
      </div>
      
      <p>Total catalog value: KES {{ totalValue }}</p>
      
      <!-- Stock status -->
      <span :class="'badge-' + stockStatus">{{ stockStatus }}</span>
      
      <!-- Yield rate -->
      <p>Yield: {{ yieldRate }}%</p>
      <p v-if="yieldWarning" class="warning">Low yield — review needed!</p>
  </div>



</template>

<style scoped>

</style>
