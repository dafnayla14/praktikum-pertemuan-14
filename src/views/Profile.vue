<template>
  <Layout>

    <div class="card">

      <div class="avatar">
        DN
      </div>

      <h2>Daffa Nayla</h2>
      <p class="subtitle">Mahasiswa Informatika</p>

      <table>

        <tr>
          <td>👤 Nama</td>
          <td>: Daffa Nayla</td>
        </tr>

        <tr>
          <td>🆔 NIM</td>
          <td>: D112411027</td>
        </tr>

        <tr>
          <td>🎓 Program Studi</td>
          <td>: Informatika</td>
        </tr>

        <tr>
          <td>📚 Mata Kuliah</td>
          <td>: Web Design II</td>
        </tr>

        <tr>
          <td>🏫 Kampus</td>
          <td>: Politeknik TEDC Bandung</td>
        </tr>

      </table>

    </div>

  </Layout>
</template>

<script setup>
import Layout from "../components/Layout.vue";
</script>

<style scoped>

.card{
    background:#fff;
    padding:35px;
    border-radius:20px;
    box-shadow:0 8px 20px rgba(0,0,0,.1);
    text-align:center;
}

.avatar{
    width:150px;
    height:150px;
    margin:auto;
    border-radius:50%;
    background:#2563eb;
    color:white;
    font-size:50px;
    font-weight:bold;
    display:flex;
    justify-content:center;
    align-items:center;
    margin-bottom:20px;
    box-shadow:0 5px 15px rgba(37,99,235,.3);
}

h2{
    color:#1f2937;
    margin-bottom:5px;
}

.subtitle{
    color:#2563eb;
    margin-bottom:25px;
}

table{
    width:100%;
    border-collapse:collapse;
}

td{
    padding:12px;
}

tr:nth-child(odd){
    background:#f3f6fb;
}

td:first-child{
    width:35%;
    font-weight:bold;
    color:#2563eb;
    text-align:left;
}

td:last-child{
    text-align:left;
}

</style>