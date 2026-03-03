<script setup>
import { useRoute } from 'vue-router'
import { useCartStore } from '../store/cartStore'

const route = useRoute()
const cart = useCartStore()

// Temporary static products (we will improve later)
const products = [
  { id: 1, title: "iPhone 15", price: 79999, image: "https://www.imagineonline.store/cdn/shop/files/iPhone_15_Blue_PDP_Image_Position-1__en-IN.jpg?v=1759733968", description: "Latest Apple smartphone." },
  { id: 2, title: "Samsung Galaxy S24", price: 69999, image: "https://www.designinfo.in/wp-content/uploads/2024/08/Samsung-Galaxy-S24-5G-AI-Smartphone-Marble-Gray-8GB-128GB-Storage-2.webp", description: "Premium Android phone." },
  { id: 3, title: "MacBook Pro", price: 149999, image: "https://www.apple.com/v/macbook-pro/av/images/meta/macbook-pro__bmu4mp5lxjiq_og.png?202602230414" },
  { id: 4, title: "Sony Headphones", price: 19999, image: "https://sony.scene7.com/is/image/sonyglobalsolutions/WH-CH720N_Product_intro_Pink_01_M?$productIntroPlatemobile$&fmt=png-alpha", description: "Noise cancelling headphones." }
]

const productId = parseInt(route.params.id)
const product = products.find(p => p.id === productId)
</script>

<template>
  <div v-if="product" class="details">
    <img :src="product.image" />
    <div class="info">
      <h2>{{ product.title }}</h2>
      <p>{{ product.description }}</p>
      <h3>₹ {{ product.price }}</h3>
      <button @click="cart.addToCart(product)">Add to Cart</button>
    </div>
  </div>

  <div v-else>
    Product not found
  </div>
</template>

<style scoped>
.details {
  display: flex;
  padding: 40px;
  gap: 40px;
}

.details img {
  width: 300px;
  object-fit: contain;
}

button {
  padding: 10px 15px;
  background: black;
  color: white;
  border: none;
  margin-top: 15px;
}
</style>