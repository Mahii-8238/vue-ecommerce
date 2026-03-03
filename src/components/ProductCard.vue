<script setup>
import { useCartStore } from '../store/cartStore'

const cart = useCartStore()

defineProps({
  product: Object
})
</script>

<template>
  <div class="card">

    <router-link :to="'/product/' + product.id">
      <img :src="product.image" alt="product" />
    </router-link>

    <router-link :to="'/product/' + product.id" class="title-link">
      <h3>{{ product.title }}</h3>
    </router-link>

    <p>₹ {{ product.price }}</p>

    <button @click="cart.addToCart(product)">
      Add to Cart
    </button>

  </div>
</template>

<style scoped>
.title-link {
  text-decoration: none;
  color: black;
}
.card {
  background: white;
  border-radius: 10px;
  padding: 20px;
  text-align: center;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
}

img {
  width: 100%;
  height: 150px;
  object-fit: contain;
}

button {
  margin-top: 10px;
  padding: 8px 12px;
  background: orange;
  color: black;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background: darkorange;
}
</style>