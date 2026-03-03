<script setup>
import { useCartStore } from './store/cartStore'
const cart = useCartStore()
</script>

<template>
  <div>
    <nav class="navbar">
      <h2 class="logo">VueShop</h2>

      <div class="nav-links">
        <router-link to="/">Home</router-link>
        <router-link to="/cart">
          🛒 Cart ({{ cart.totalItems }})
        </router-link>
      </div>
    </nav>

    <router-view />
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: #f5f5f5;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 40px;
  background: #111;
  color: white;
}

.logo {
  margin: 0;
}

.nav-links a {
  color: white;
  margin-left: 20px;
  text-decoration: none;
  font-weight: 500;
}

.nav-links a:hover {
  color: orange;
}
</style>