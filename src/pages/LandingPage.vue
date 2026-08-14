<template>
  <main>
    <div class="hiro">
      <h1>Selamat Datang di Onlineshop Sekolah</h1>
      <p>Sedia barang yang tidak ada</p>
      <RouterLink to="/product" class="btn-grad">Lihat Produk</RouterLink>
    </div>

    <div class="video">
      <video controls autoplay width="480" muted loop> 
      <source src="/video/promo-toko.mp4" type="video/mp4" /> 
      Browser kamu tidak mendukung pemutaran video. 
    </video> 
    </div>

    <div class="fitur">
      <div class="box">
        <p>📈</p>
        <h3>Kualitas mantap</h3>
        <p>Menjamin barang dengan kualitas terbaik</p>
      </div>
      <div class="box">
        <p>🏠</p>
        <h3>COD Dimana saja</h3>
        <p>Siap COD kapan pun dan dimana pun</p>
      </div>
      <div class="box">
        <p>💸</p>
        <h3>Harga terjangkau</h3>
        <p>Memberikan harga terbaik dengan penawaran yang masuk akal</p>
      </div>
    </div>
  </main>
</template>
<style>
.hiro {
  width: 100%;
  height: 190px;
  background: linear-gradient(135deg, var(--primary), var(--secondary));
  text-align: center;
  color: white;
  margin: auto;
  padding: 20px 0;
  display:flex;
  justify-content:center;
  flex-direction:column;
}

.hiro p {
  color: #dbeafe;
  font-weight: bold;
  margin: 10px 0;
}

.hiro .btn-grad {
  width: fit-content !important;
  max-width: fit-content;
  align-self: center;
}

.btn-grad {
  background-image: linear-gradient(
    to right,
    #314755 0%,
    #26a0da 51%,
    #314755 100%
  );
}

.btn-grad {
  margin: 10px;
  padding: 15px 45px;
  text-align: center;
  text-transform: uppercase;
  transition: 0.5s;
  background-size: 200% auto;
  color: white;
  box-shadow: 0 0 20px #eee;
  border-radius: 40px;
  display: inline-block;
  outline: none;
  border: none;
  text-decoration: none;
  font-weight: bold;
}

.btn-grad:hover {
  background-position: right center;
  color: #fff;
  text-decoration: none;
}

.fitur {
  display: flex;
  justify-content: center;
  width: 100%;
  gap: 30px;
  flex-wrap: wrap;
}

.fitur p {
  font-size: 20px;
}

.box {
  width: 300px;
  height: auto;
  box-shadow: 0 8px 25px rgba(30, 42, 94, 0.12);
  border-radius: 20px;
  text-align: center;
  padding: 20px;
  margin: 30px 0;
}

.video {
  display: flex;
  justify-content: center;
  margin-top: 30px;
}

.video video {
  margin-top: 16px; 
  border-radius: 10px; 
  display: block; 
}
</style>
