<template>
  <section class="hero">
    <div class="container hero-content">
      <h1 class="hero-title">
        Ремонт бытовой техники<br />на дому у клиента
      </h1>
      <p class="hero-subtitle">
        Частный мастер с опытом более 10 лет. Выезд на дом в течение 2 часов.
        Гарантия на все работы до 12 месяцев.
      </p>
      <div class="hero-features">
        <div class="feature">
          <span class="feature-icon">⏱</span>
          <span>Быстрый выезд</span>
        </div>
        <div class="feature">
          <span class="feature-icon">✓</span>
          <span>Гарантия качества</span>
        </div>
        <div class="feature">
          <span class="feature-icon">₽</span>
          <span>Доступные цены</span>
        </div>
      </div>
      <a href="#contact" class="btn btn-hero">Вызвать мастера</a>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, var(--color-bg-dark) 0%, var(--color-bg-medium) 100%);
  padding-top: 80px;
}

.hero-content {
  text-align: center;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 700;
  margin-bottom: 20px;
  color: var(--color-text-primary);
}

.hero-subtitle {
  font-size: 1.2rem;
  color: var(--color-text-secondary);
  max-width: 600px;
  margin: 0 auto 40px;
}

.hero-features {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin-bottom: 40px;
  flex-wrap: wrap;
}

.feature {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.feature-icon {
  font-size: 2.5rem;
  color: var(--color-accent);
}

.feature span:last-child {
  color: var(--color-text-secondary);
  font-size: 0.9rem;
}

.btn-hero {
  padding: 16px 48px;
  font-size: 1.1rem;
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 2rem;
  }
  
  .hero-subtitle {
    font-size: 1rem;
  }
  
  .hero-features {
    gap: 20px;
  }
}
</style>
