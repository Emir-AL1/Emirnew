<template>
  <div>
    <nav>
      <router-link to="/admin" v-if="isLoggedIn && userId === '1'">Админка</router-link>
      <router-link to="/">Каталог</router-link>
      <router-link to="/cart">Корзина</router-link>
      <router-link to="/register">Регистрация</router-link>
      <router-link to="/login" v-if="!isLoggedIn">Вход</router-link>
      <button v-if="isLoggedIn" @click="logout">Выйти</button>
    </nav>
    <router-view />
  </div>
</template>

<script setup>
import { computed } from 'vue'

const isLoggedIn = computed(() => !!localStorage.getItem('token'))
const userId = computed(() => localStorage.getItem('userId'))

const logout = () => {
  localStorage.removeItem('token')
  localStorage.removeItem('userId')
  window.location.href = '/login'
}
</script>

<style>
nav { background: #333; padding: 15px; }
nav a, nav button { color: white; margin: 0 10px; text-decoration: none; background: none; border: none; cursor: pointer; font-size: 16px; }
nav a:hover, nav button:hover { text-decoration: underline; }
</style>