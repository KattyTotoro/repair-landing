<template>
  <footer class="footer">
    <div class="container footer-content">
      <div class="footer-section">
        <div class="footer-logo">
          <span class="logo-icon">🔧</span>
          <span class="logo-text">РемонтБытТех</span>
        </div>
        <p class="footer-desc">
          Частный мастер по ремонту бытовой техники.
          Качество, гарантия, доступные цены.
        </p>
      </div>
      <div class="footer-section">
        <h4 class="footer-title">Услуги</h4>
        <ul class="footer-links">
          <li><a href="#services">Стиральные машины</a></li>
          <li><a href="#services">Холодильники</a></li>
          <li><a href="#services">Плиты и духовки</a></li>
          <li><a href="#services">Посудомоечные машины</a></li>
        </ul>
      </div>
      <div class="footer-section">
        <h4 class="footer-title">Контакты</h4>
        <div class="footer-contacts">
          <a href="tel:+79991234567">+7 (999) 123-45-67</a>
          <a href="mailto:master@repair.ru">master@repair.ru</a>
          <span>Ежедневно 8:00 - 22:00</span>
        </div>
      </div>
    </div>
    <div class="footer-bottom">
      <div class="container">
        <p>&copy; 2026 РемонтБытТех. Все права защищены.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background-color: var(--color-bg-dark);
  border-top: 1px solid var(--color-border);
  padding: 50px 0 0;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 40px;
  padding-bottom: 40px;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1.3rem;
  font-weight: 700;
  margin-bottom: 15px;
}

.logo-icon {
  font-size: 1.8rem;
}

.logo-text {
  color: var(--color-text-primary);
}

.footer-desc {
  color: var(--color-text-secondary);
  font-size: 0.95rem;
}

.footer-title {
  font-size: 1.1rem;
  color: var(--color-text-primary);
  margin-bottom: 20px;
}

.footer-links {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-links a {
  color: var(--color-text-secondary);
  transition: color 0.3s;
}

.footer-links a:hover {
  color: var(--color-accent);
  text-decoration: none;
}

.footer-contacts {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-contacts a {
  color: var(--color-text-secondary);
  transition: color 0.3s;
}

.footer-contacts a:hover {
  color: var(--color-accent);
  text-decoration: none;
}

.footer-contacts span {
  color: var(--color-text-secondary);
}

.footer-bottom {
  background-color: var(--color-bg-medium);
  padding: 20px 0;
  text-align: center;
}

.footer-bottom p {
  color: var(--color-text-secondary);
  font-size: 0.9rem;
}
</style>
