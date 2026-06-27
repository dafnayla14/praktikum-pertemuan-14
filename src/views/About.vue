<template>
  <Layout>
    <div class="card">
      <h1>📖 About</h1>

      <p>
        Website ini merupakan hasil praktikum mata kuliah Web Design II
        menggunakan Vue 3 dan Vue Router.
      </p>

      <br>

      <h3>Teknologi yang digunakan</h3>

      <ul>
        <li>✅ Vue 3</li>
        <li>✅ Vue Router</li>
        <li>✅ Tailwind CSS</li>
        <li>✅ Vite</li>
      </ul>

      <br>

      <p>
        Tujuan website ini adalah mempelajari navigasi antar halaman
        menggunakan Vue Router dengan tampilan yang lebih modern.
      </p>

    </div>
  </Layout>
</template>

<script setup>
import Layout from "../components/Layout.vue";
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
    margin-bottom:15px;
}

ul{
    margin-left:20px;
}

li{
    margin:8px 0;
}
</style>