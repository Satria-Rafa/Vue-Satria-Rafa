<script setup>
import ProductCard from "../components/ProductCard.vue";

const daftarProduk = [
  {
    id: 1,
    nama: "Mind Stone",
    harga: 10000000000000,
    gambar: "/photo/mind.jpg",
  },
  {
    id: 2,
    nama: "Power Stone",
    harga: 10000000000000,
    gambar: "/photo/power.jpg",
  },
  {
    id: 3,
    nama: "Reality Stone",
    harga: 10000000000000,
    gambar: "/photo/reality.webp",
  },
  {
    id: 4,
    nama: "Soul Stone",
    harga: 10000000000000,
    gambar: "/photo/soul.jpg",
  },
  {
    id: 5,
    nama: "Space Stone",
    harga: 10000000000000,
    gambar: "/photo/space.jpg",
  },
  {
    id: 6,
    nama: "Time Stone",
    harga: 10000000000000,
    gambar: "/photo/time.jpg",
  },
  {
    id: 7,
    nama: "Gauntlet",
    harga: 10000000000000,
    gambar: "/photo/gauntlet.avif",
  },
  {
    id: 8,
    nama: "Arc-reactor",
    harga: 10000000000000,
    gambar: "/photo/reactor.jpg",
  },
  {
    id: 9,
    nama: "Mjolnir",
    harga: 10000000000000,
    gambar: "/photo/mjolnir.jpg",
  },
  {
    id: 10,
    nama: "Gamma Radiation",
    harga: 10000000000000,
    gambar: "/photo/gamma.webp",
  },
];
</script>

<template>
  <main>
    <div class="hiro">
      <h1>Produk Kami</h1>
    </div>

    <div class="grid">
      <ProductCard
        v-for="produk in daftarProduk"
        :key="produk.id"
        :nama="produk.nama"
        :harga="produk.harga"
        :gambar="produk.gambar"
      />
    </div>
  </main>
</template>

<style scoped>
.grid {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  justify-content: center;
}
</style>
