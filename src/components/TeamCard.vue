<script setup>
defineProps(["nama", "jabatan", "gambar"]);
</script>

<template>
  <div class="card">
    <img :src="gambar" :alt="nama" />
    <h3>{{ nama }}</h3>
    <p>{{ jabatan }}</p>
  </div>
</template>

<style scoped>
.card {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 14px;
  width: 200px;
  text-align: center;
  box-shadow: 0 8px 25px rgba(30, 42, 94, 0.12);
  margin: 20px 0;
}
.card img {
  width: 120px;
  height: 120px;
  object-fit: cover;
  border-radius: 50%;
  display: block;
  margin: 0 auto 15px;
}
</style>
