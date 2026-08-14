src/components/ProductCard.vue (bagian script)
<script setup>
import { ref } from "vue";

defineProps(["nama", "harga", "gambar"]);

const gambarDipilih = ref(null);

function bukaPreview(src) {
  gambarDipilih.value = src;
}
function tutupPreview() {
  gambarDipilih.value = null;
}

// --- bagian baru: efek suara ---
function tambahKeKeranjang(nama) {
  const suara = new Audio("/audio/notifikasi.wav");
  suara.play();
  alert(`${nama} ditambahkan ke keranjang!`);
}
</script>

<template>
  <div class="card">
    <img :src="gambar" :alt="nama" @click="bukaPreview(gambar)" />
    <h3>{{ nama }}</h3>
    <p>Rp {{ harga.toLocaleString("id-ID") }}</p>
    <button @click="tambahKeKeranjang(nama)" class="btn-grad">
      Tambah ke Keranjang
    </button>
  </div>

  <div v-if="gambarDipilih" class="preview-overlay" @click="tutupPreview">
    <img :src="gambarDipilih" class="preview-besar" />
  </div>
</template>

<style scoped>
.card {
  box-shadow: 0 8px 25px rgba(30, 42, 94, 0.12);
  border-radius: 10px;
  padding: 14px;
  width: 400px;
  text-align: center;
  margin: 40px 0;
  justify-content: center;
  display: flex;
  flex-direction: column;
}

.card img {
  width: 100%;
  height: 300px;
  border-radius: 6px;
  cursor: pointer;
  object-fit: cover;
}

.preview-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: zoom-out;
}
.preview-besar {
  max-width: 80%;
  max-height: 80%;
  border-radius: 8px;
}
</style>
