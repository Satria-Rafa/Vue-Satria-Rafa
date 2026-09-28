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
  <div
    class="flex flex-col justify-center w-[400px] my-10 p-[14px] text-center rounded-[10px] shadow-[0_8px_25px_rgba(30,42,94,0.12)]"
  >
    <img
      :src="gambar"
      :alt="nama"
      @click="bukaPreview(gambar)"
      class="w-full h-[300px] rounded-[6px] cursor-pointer object-cover"/>

    <h3>{{ nama }}</h3>

    <p>Rp {{ harga.toLocaleString("id-ID") }}</p>

    <button
      @click="tambahKeKeranjang(nama)"
      class="btn-grad">
      Tambah ke Keranjang
    </button>
  </div>

  <div
    v-if="gambarDipilih"
    class="fixed top-0 left-0 w-full h-full bg-black/70 flex items-center justify-center cursor-zoom-out"
    @click="tutupPreview">
    <img
      :src="gambarDipilih"
      class="max-w-[80%] max-h-[80%] rounded-[8px]"
    />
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
