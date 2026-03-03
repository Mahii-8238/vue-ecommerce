<script setup>
import { ref, computed } from 'vue'
import ProductCard from '../components/ProductCard.vue'

const searchQuery = ref("")
const sortOption = ref("")

const products = ref([
  { id: 1, title: "iPhone 15", price: 79999, image: "https://www.imagineonline.store/cdn/shop/files/iPhone_15_Blue_PDP_Image_Position-1__en-IN.jpg?v=1759733968" },
  { id: 2, title: "Samsung Galaxy S24", price: 69999, image: "https://www.designinfo.in/wp-content/uploads/2024/08/Samsung-Galaxy-S24-5G-AI-Smartphone-Marble-Gray-8GB-128GB-Storage-2.webp" },
  { id: 3, title: "MacBook Pro", price: 149999, image: "https://www.apple.com/v/macbook-pro/av/images/meta/macbook-pro__bmu4mp5lxjiq_og.png?202602230414" },
  { id: 4, title: "Sony Headphones", price: 19999, image: "https://sony.scene7.com/is/image/sonyglobalsolutions/WH-CH720N_Product_intro_Pink_01_M?$productIntroPlatemobile$&fmt=png-alpha" }
])

const filteredProducts = computed(() => {
  let filtered = products.value.filter(product =>
    product.title.toLowerCase().includes(searchQuery.value.toLowerCase())
  )

  if (sortOption.value === "low") {
    filtered.sort((a, b) => a.price - b.price)
  }

  if (sortOption.value === "high") {
    filtered.sort((a, b) => b.price - a.price)
  }

  return filtered
})
</script>
<template>
  <div class="container">
    <h2>Products</h2>

    <div class="controls">
      <input
        type="text"
        placeholder="Search products..."
        v-model="searchQuery"
      />

      <select v-model="sortOption">
        <option value="">Sort By</option>
        <option value="low">Price: Low to High</option>
        <option value="high">Price: High to Low</option>
      </select>
    </div>

    <div class="grid">
      <ProductCard
        v-for="product in filteredProducts"
        :key="product.id"
        :product="product"
      />
    </div>
  </div>
</template>
<style scoped>
.controls {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
}

input {
  padding: 8px;
  width: 250px;
}

select {
  padding: 8px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 25px;
}

</style>