<script setup>
import { useCartStore } from '../store/cartStore'
import { ref, computed } from 'vue'

const cart = useCartStore()

// Customer details
const customerName = ref("")
const customerAddress = ref("")

// Auto Order ID
const orderId = "ORD-" + Math.floor(Math.random() * 1000000)

// GST calculation
const gstRate = 0.18

const subtotal = computed(() => cart.totalPrice)
const gstAmount = computed(() => subtotal.value * gstRate)
const grandTotal = computed(() => subtotal.value + gstAmount.value)
const printInvoice = () => {
  window.print()
}
</script>

<template>
  <div class="container">
    <h2>Your Cart</h2>

    <div v-if="cart.items.length === 0">
      Cart is empty 🛒
    </div>

    <div v-else>
      <div class="cart-item" v-for="item in cart.items" :key="item.id">
        <img :src="item.image" />

        <div class="details">
          <h3>{{ item.title }}</h3>
          <p>₹ {{ item.price }}</p>

          <div class="quantity">
            <button @click="cart.decreaseQuantity(item.id)">-</button>
            <span>{{ item.quantity }}</span>
            <button @click="cart.increaseQuantity(item.id)">+</button>
          </div>

          <button class="remove" @click="cart.removeItem(item.id)">
            Remove
          </button>
        </div>
      </div>

      <h3 class="total">
        Total: ₹ {{ cart.totalPrice }}
      </h3>
    </div>
  </div>
  <div class="bill" v-if="cart.items.length > 0">
  <h2>🧾 Tax Invoice</h2>

  <div class="invoice-info">
    <p><strong>Order ID:</strong> {{ orderId }}</p>
    <p><strong>Date:</strong> {{ new Date().toLocaleDateString() }}</p>
  </div>

  <div class="customer">
    <input v-model="customerName" placeholder="Customer Name" />
    <textarea v-model="customerAddress" placeholder="Customer Address"></textarea>
  </div>

  <table>
    <thead>
      <tr>
        <th>Product</th>
        <th>Price</th>
        <th>Qty</th>
        <th>Total</th>
      </tr>
    </thead>

    <tbody>
      <tr v-for="item in cart.items" :key="item.id">
        <td>{{ item.title }}</td>
        <td>₹ {{ item.price }}</td>
        <td>{{ item.quantity }}</td>
        <td>₹ {{ item.price * item.quantity }}</td>
      </tr>
    </tbody>
  </table>

  <div class="summary">
    <p>Subtotal: ₹ {{ subtotal }}</p>
    <p>GST (18%): ₹ {{ gstAmount.toFixed(2) }}</p>
    <h3>Grand Total: ₹ {{ grandTotal.toFixed(2) }}</h3>
  </div>

  <button class="print-btn" @click="printInvoice">
    🖨 Print Invoice
  </button>
</div>
</template>

<style scoped>
.container {
  padding: 20px;
}

.cart-item {
  display: flex;
  border: 1px solid #ddd;
  padding: 15px;
  margin-bottom: 15px;
  border-radius: 8px;
}

.cart-item img {
  width: 120px;
  height: 120px;
  object-fit: contain;
}

.details {
  margin-left: 20px;
}

.quantity button {
  margin: 0 5px;
  padding: 5px 10px;
}

.remove {
  margin-top: 10px;
  background: red;
  color: white;
  border: none;
  padding: 6px 10px;
}

.total {
  margin-top: 20px;
}
.bill {
  margin-top: 40px;
  padding: 30px;
  background: white;
  border-radius: 10px;
}

.invoice-info {
  display: flex;
  justify-content: space-between;
}

.customer input,
.customer textarea {
  width: 100%;
  margin: 10px 0;
  padding: 8px;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}

th, td {
  border: 1px solid #ddd;
  padding: 8px;
  text-align: center;
}

th {
  background: #f4f4f4;
}

.summary {
  text-align: right;
  margin-top: 20px;
}

.print-btn {
  margin-top: 20px;
  padding: 10px 15px;
  background: green;
  color: white;
  border: none;
  cursor: pointer;
}
</style>