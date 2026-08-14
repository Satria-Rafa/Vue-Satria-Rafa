<template>
  <nav class="nav-bar">
    <h2>SMK Yadika Soreang - Olshop</h2>

    <div class="menu">
      |<RouterLink to="/">Home</RouterLink>   |
      <RouterLink to="/about">About</RouterLink>    |
      <RouterLink to="/product">Product</RouterLink>    |
      <RouterLink to="/contact">Contact</RouterLink>    |
      <RouterLink to="/testimoni">Testimoni</RouterLink>    |
    </div>
  </nav>
</template>

<style>
.nav-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
}

.menu {
  display: flex;
  gap: 20px; /* Jarak antar menu */
}

.menu a {
  text-decoration: none;
  color: black;
  font-weight: bold;
  transition:.4s;
}

.menu a:hover {
  color: #2563eb;
}
</style>
