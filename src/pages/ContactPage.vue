<template>
  <main>
    <div class="hiro">
      <h1>Hubungi Kami</h1>
    </div>

    <div class="contact">
      <!-- Info Kontak -->
      <div class="info">
        <h2>Info Kontak</h2>

        <p>📍 <strong>Alamat</strong></p>
        <span>Jl. Pendidikan No. 1, Soreang, Kab. Bandung</span>

        <p>📞 <strong>Telepon</strong></p>
        <span>(022) 123-4567</span>

        <p>✉️ <strong>Email</strong></p>
        <span>onlineshop@smkyadikasoreang.sch.id</span>
      </div>

      <!-- Formulir -->
      <div class="form">
        <h2>Kirim Pesan</h2>

        <label>Nama</label>
        <input type="text" placeholder="Nama kamu" />

        <label>Email</label>
        <input type="email" placeholder="email@contoh.com" />

        <label>Pesan</label>
        <textarea placeholder="Tulis pesan..."></textarea>

        <button>Kirim</button>
      </div>
    </div>
  </main>
</template>

<style>
.contact {
  display: flex;
  justify-content: center;
  gap: 60px;
  padding: 45px;
}

.info {
  width: 300px;
}

.info h2 {
  color: var(--primary);
  margin-bottom: 20px;
}

.info p {
  margin-top: 20px;
  margin-bottom: 5px;
}

.info span {
  color: #999;
  font-size: 14px;
  margin-left: 20px;
}

.form {
  width: 350px;
  padding: 25px;
  background: #f8f9fc;
  border-radius: 15px;
  box-shadow: 0 8px 25px rgba(30, 42, 94, 0.1);
}

.form h2 {
  color: var(--primary);
  margin-bottom: 20px;
}

.form label {
  display: block;
  margin-top: 12px;
  margin-bottom: 5px;
  font-size: 14px;
  font-weight: bold;
  color: #666;
}

.form input,
.form textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  outline: none;
}

.form textarea {
  height: 100px;
  resize: none;
}

.form input:focus,
.form textarea:focus {
  border-color: var(--secondary);
}

.form button {
  margin-top: 15px;
  padding: 10px 25px;
  border: none;
  border-radius: 999px;
  background: linear-gradient(135deg, var(--primary), var(--secondary));
  color: white;
  font-weight: bold;
  cursor: pointer;
}
</style>
