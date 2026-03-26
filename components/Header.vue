<template>
  <header class="header">
    <div class="container header-content">
      <div class="logo">
        <span class="logo-icon">🔧</span>
        <span class="logo-text">РемонтБытТех</span>
      </div>
      <nav class="nav">
        <a href="#services">Услуги</a>
        <a href="#prices">Цены</a>
        <a href="#reviews">Отзывы</a>
        <a href="#zone">Зона выезда</a>
        <a href="#contact">Контакты</a>
      </nav>
      <a href="#contact" class="btn btn-header">Заказать ремонт</a>
    </div>
  </header>
</template>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background-color: rgba(26, 26, 26, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--color-border);
  z-index: 1000;
  padding: 15px 0;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1.5rem;
  font-weight: 700;
}

.logo-icon {
  font-size: 2rem;
}

.logo-text {
  color: var(--color-text-primary);
}

.nav {
  display: flex;
  gap: 30px;
}

.nav a {
  color: var(--color-text-secondary);
  transition: color 0.3s;
}

.nav a:hover {
  color: var(--color-accent);
  text-decoration: none;
}

.btn-header {
  padding: 10px 24px;
  font-size: 0.9rem;
}

@media (max-width: 768px) {
  .nav {
    display: none;
  }
  
  .btn-header {
    display: none;
  }
}
</style>
