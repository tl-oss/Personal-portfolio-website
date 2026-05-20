<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <p>© 2024 DevPortfolio. 用 ❤️ 和 Vue 3 构建</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.footer {
  background: $text-primary;
  color: white;
  padding: 30px 0;
  text-align: center;

  .footer-content {
    p {
      opacity: 0.8;
      font-size: 0.95rem;
    }
  }
}
</style>
