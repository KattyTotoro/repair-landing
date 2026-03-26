<template>
  <section id="prices" class="section prices">
    <div class="container">
      <h2 class="section-title">Цены на услуги</h2>
      <div class="prices-table">
        <div class="price-row header-row">
          <span class="price-service">Услуга</span>
          <span class="price-cost">Стоимость</span>
        </div>
        <div class="price-row" v-for="price in prices" :key="price.service">
          <span class="price-service">{{ price.service }}</span>
          <span class="price-cost">{{ price.cost }}</span>
        </div>
      </div>
      <p class="prices-note">
        * Окончательная стоимость зависит от сложности поломки и стоимости запчастей.
        Точную цену назову после диагностики.
      </p>
    </div>
  </section>
</template>

<script setup>
const prices = [
  { service: 'Выезд и диагностика', cost: 'Бесплатно*' },
  { service: 'Ремонт стиральных машин', cost: 'от 1500 ₽' },
  { service: 'Ремонт холодильников', cost: 'от 2000 ₽' },
  { service: 'Ремонт плит и духовок', cost: 'от 1200 ₽' },
  { service: 'Ремонт посудомоечных машин', cost: 'от 1500 ₽' },
  { service: 'Замена ТЭНа', cost: 'от 800 ₽' },
  { service: 'Замена насоса', cost: 'от 1000 ₽' },
  { service: 'Заправка фреоном', cost: 'от 2500 ₽' },
  { service: 'Замена подшипников', cost: 'от 3000 ₽' },
  { service: 'Ремонт электроники', cost: 'от 1500 ₽' }
]
</script>

<style scoped>
.prices {
  background-color: var(--color-bg-dark);
}

.prices-table {
  max-width: 800px;
  margin: 0 auto 30px;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  overflow: hidden;
}

.price-row {
  display: flex;
  justify-content: space-between;
  padding: 15px 20px;
  border-bottom: 1px solid var(--color-border);
}

.price-row:last-child {
  border-bottom: none;
}

.header-row {
  background-color: var(--color-bg-light);
  font-weight: 600;
  color: var(--color-accent);
}

.price-row:not(.header-row):nth-child(even) {
  background-color: var(--color-bg-medium);
}

.price-service {
  color: var(--color-text-primary);
}

.price-cost {
  color: var(--color-accent);
  font-weight: 600;
}

.prices-note {
  text-align: center;
  color: var(--color-text-secondary);
  font-size: 0.9rem;
  max-width: 600px;
  margin: 0 auto;
}

@media (max-width: 600px) {
  .price-row {
    flex-direction: column;
    gap: 5px;
  }
  
  .price-cost {
    text-align: right;
  }
}
</style>
