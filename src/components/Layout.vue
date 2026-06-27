<template>
  <div class="container">
    <Header />

    <div class="content">
      <Sidebar />

      <main class="main">
        <slot />
      </main>
    </div>
  </div>
</template>

<script setup>
import Header from "./Header.vue";
import Sidebar from "./Sidebar.vue";
</script>

<style scoped>
.container{
    min-height:100vh;
}

.content{
    display:flex;
}

.main{
    flex:1;
    padding:30px;
    background:#f4f7fb;
}
</style>