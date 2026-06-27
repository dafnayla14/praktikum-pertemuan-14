<template>
  <aside class="w-64 min-h-screen bg-slate-800 text-white">
    <div class="p-6 text-center border-b border-slate-700">
      <h2 class="text-2xl font-bold">Vue 3</h2>
      <p class="text-sm text-gray-300">Praktikum Layout</p>
    </div>

    <nav class="flex flex-col p-4 gap-2">
      <RouterLink to="/" class="menu">🏠 Home</RouterLink>
      <RouterLink to="/about" class="menu">📖 About</RouterLink>
      <RouterLink to="/contact" class="menu">📞 Contact</RouterLink>
      <RouterLink to="/profile" class="menu">👤 Profile</RouterLink>
      <RouterLink to="/gallery" class="menu">🖼 Gallery</RouterLink>
    </nav>
  </aside>
</template>

<script setup>
import { RouterLink } from "vue-router";
</script>

<style scoped>
.menu{
    padding:12px;
    border-radius:8px;
    text-decoration:none;
    color:white;
    transition:.3s;
}

.menu:hover{
    background:#3b82f6;
    padding-left:20px;
}

.router-link-active{
    background:#2563eb;
}
</style>