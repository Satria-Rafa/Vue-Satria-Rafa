<script setup>
defineProps(["nama", "komentar", "rating"]);
</script>

<template>
  <div class="testimoni-card">
    <h3>{{ nama }}</h3>
    <p>{{ komentar }}</p>
    <span>{{ rating }}</span>
  </div>
</template>

<style scoped>
.testimoni-card {
  width: 250px;
  padding: 20px;
  border-radius: 15px;
  background: white;
  box-shadow: 0 8px 25px rgba(30, 42, 94, 0.12);
  text-align: center;
}
</style>