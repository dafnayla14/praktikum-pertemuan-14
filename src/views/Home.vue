<template>
  <Layout>
    <div class="card">
      <h1>🏠 Selamat Datang</h1>

      <p>
        Ini adalah halaman Home praktikum Vue Router.
      </p>

      <RouterLink to="/about" class="btn">
        Mulai Belajar
      </RouterLink>

    </div>
  </Layout>
</template>

<script setup>
import Layout from "../components/Layout.vue";
import { RouterLink } from "vue-router";
</script>

<style scoped>
.card{
    background:white;
    padding:30px;
    border-radius:15px;
    box-shadow:0 5px 15px rgba(0,0,0,.1);
}

h1{
    color:#2563eb;
}

.btn{
    display:inline-block;
    margin-top:20px;
    background:#2563eb;
    color:white;
    padding:12px 20px;
    border-radius:8px;
    text-decoration:none;
    transition:.3s;
}

.btn:hover{
    background:#1d4ed8;
}
</style>