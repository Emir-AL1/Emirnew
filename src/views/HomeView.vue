<template>
  <div class="products">
    <h1 class="title">🏋️ Спортивное питание</h1>
    <div class="product-grid">
      <div v-for="product in products" :key="product.id" class="product-card">
        <div class="card-inner">
          <img :src="product.image_url" :alt="product.name" style="width:100%; height:200px; object-fit:cover;">
          <h3>{{ product.name }}</h3>
          <p class="price">{{ product.price }} ₽</p>
          <button @click="addToCart(product.id)" class="add-to-cart">🛒 В корзину</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const products = ref([])

const fetchProducts = async () => {
  try {
    const response = await axios.get('http://localhost:5000/api/products')
    products.value = response.data
  } catch (error) {
    console.error('Ошибка загрузки товаров:', error)
  }
}

const addToCart = async (productId) => {
  const token = localStorage.getItem('token')
  if (!token) {
    alert('Сначала войдите в систему')
    return
  }
  try {
    await axios.post('http://localhost:5000/api/cart/add', 
      { product_id: productId, quantity: 1 },
      { headers: { Authorization: `Bearer ${token}` } }
    )
    alert('✅ Товар добавлен в корзину!')
  } catch (error) {
    console.error('Ошибка:', error)
    alert('❌ Ошибка при добавлении')
  }
}

onMounted(() => {
  fetchProducts()
})
</script>

<style scoped>
.products {
  padding: 40px 20px;
  max-width: 1200px;
  margin: 0 auto;
}
.title {
  text-align: center;
  color: white;
  font-size: 2.5rem;
  margin-bottom: 40px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
}
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 30px;
}
.product-card {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  transition: all 0.4s ease;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}
.product-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 25px 40px rgba(0,0,0,0.2);
}
.card-inner {
  padding: 20px;
  text-align: center;
}
.product-card img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  border-radius: 15px;
  transition: transform 0.3s;
}
.product-card:hover img {
  transform: scale(1.05);
}
.product-card h3 {
  margin: 15px 0 10px;
  color: #333;
  font-size: 1.3rem;
}
.price {
  font-size: 1.5rem;
  font-weight: bold;
  color: #4CAF50;
  margin: 10px 0;
}
.add-to-cart {
  background: linear-gradient(135deg, #4CAF50 0%, #45a049 100%);
  color: white;
  border: none;
  padding: 12px 25px;
  border-radius: 30px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s;
}
.add-to-cart:hover {
  transform: scale(1.05);
  box-shadow: 0 5px 20px rgba(76,175,80,0.4);
}
</style>