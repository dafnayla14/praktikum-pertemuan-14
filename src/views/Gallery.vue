<template>
  <Layout>
    <div class="card">

      <h1>🖼 Gallery</h1>
      <p class="subtitle">
        Koleksi inspirasi aesthetic Gen Z 2026.
      </p>

      <div class="gallery">

        <img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=600" alt="Workspace">

        <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=600" alt="Coding">

        <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=600" alt="Laptop">

        <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=600" alt="Meeting">

        <img src="https://images.unsplash.com/photo-1517694712202-14dd9538aa97?w=600" alt="Setup">

        <img src="https://images.unsplash.com/photo-1499951360447-b19be8fe80f5?w=600" alt="Cafe">

      </div>

    </div>
  </Layout>
</template>

<script setup>
import Layout from "../components/Layout.vue";
</script>

<style scoped>

.card{
    background:#fff;
    padding:30px;
    border-radius:18px;
    box-shadow:0 8px 20px rgba(0,0,0,.08);
}

h1{
    color:#2563eb;
    margin-bottom:8px;
}

.subtitle{
    color:#666;
    margin-bottom:25px;
}

.gallery{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
}

.gallery img{
    width:100%;
    height:220px;
    object-fit:cover;
    border-radius:18px;
    cursor:pointer;
    transition:.35s;
    box-shadow:0 8px 18px rgba(0,0,0,.12);
}

.gallery img:hover{
    transform:translateY(-8px) scale(1.03);
    box-shadow:0 15px 30px rgba(37,99,235,.25);
}

@media(max-width:900px){
    .gallery{
        grid-template-columns:repeat(2,1fr);
    }
}

@media(max-width:600px){
    .gallery{
        grid-template-columns:1fr;
    }
}

</style>