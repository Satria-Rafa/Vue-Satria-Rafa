<script setup>
import TestimoniCard from "../components/TestimoniCard.vue";
const daftarTestimoni = [
  {
    id: 1,
    nama: "Budi",
    komentar: "Barangnya unik dan sesuai pesanan!",
    rating: "★★★★★",
  },
  {
    id: 2,
    nama: "Rina",
    komentar: "Pengiriman cepat dan barang bagus.",
    rating: "★★★★☆",
  },
  {
    id: 3,
    nama: "Doni",
    komentar: "Tokonya menarik, banyak barang langka.",
    rating: "★★★★★",
  },
];
</script>

<template>
  <main>
    <div class="hiro">
      <h1>Testimoni</h1>
    </div>
    <div class="testi">
      <TestimoniCard
        v-for="testimoni in daftarTestimoni"
        :key="testimoni.id"
        :nama="testimoni.nama"
        :komentar="testimoni.komentar"
        :rating="testimoni.rating"
      />
    </div>
  </main>
</template>
<style>
.testi {
  display: flex;
  justify-content: center;
  margin-top:30px;
}
</style>
