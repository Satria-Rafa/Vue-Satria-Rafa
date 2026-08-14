<template>
  <main>
    <div class="hiro">
      <h1>Tentang Kami</h1>
    </div>

  <div class="berita">
    <div class="cerita">
      <h1>Cerita Kami</h1>
      <p>
        Setelah berhasil mengalahkan biji ungu, kami para Avengers memilih mencoba dunia
        teknologi di SMK Yadika Soreang. Mereka membuat aplikasi online shop
        yang menjual berbagai barang luar angkasa dan tidak tersedia di toko
        biasa. Kini, kami menggunakan kemampuan masing-masing untuk
        mengembangkan aplikasi dan mencari barang-barang unik bagi para pembeli.
      </p>
    </div>

    <div class="gambar">
      <img src="/photo/apenger.avif" alt="Toko Online" />
    </div>
  </div>

  <div class="anggota">
    <h1>Anggota Kami</h1>
    <div class="tim">
      <TeamCard
        v-for="anggota in daftarTim"
        :key="anggota.id"
        :nama="anggota.nama"
        :jabatan="anggota.jabatan"
        :gambar="anggota.gambar"
      />
    </div>
  </div>
  </main>
</template>
<script setup>
import TeamCard from "../components/TeamCard.vue";

const daftarTim = [
  {
    id: 1,
    nama: "Thor",
    jabatan: "Pimpro",
    gambar: "/photo/thor.webp",
  },
  {
    id: 2,
    nama: "Tony Stark",
    jabatan: "Programmer",
    gambar: "/photo/tony.jpg",
  },
  {
    id: 3,
    nama: "Hulk",
    jabatan: "Tukang pukul",
    gambar: "/photo/hulk.avif",
  },
];
</script>

<style>
.anggota h1 {
  text-align: center;
}

.tim {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

.berita {
  display: flex;
  align-items: center;
  gap: 40px;
  width: 90%;
  margin: 50px auto;
}

.cerita {
  flex: 1;
}

.cerita h1 {
  text-align: center;
  margin-bottom: 20px;
}

.cerita p {
  text-align: left;
}

.gambar {
  flex: 1;
}

.gambar img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  border-radius: 20px;
}
</style>
