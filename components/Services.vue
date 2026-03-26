<template>
  <section id="services" class="section services">
    <div class="container">
      <h2 class="section-title">Услуги</h2>
      <div class="services-grid">
        <div class="service-card" v-for="service in services" :key="service.name">
          <div class="service-icon">{{ service.icon }}</div>
          <h3 class="service-name">{{ service.name }}</h3>
          <p class="service-desc">{{ service.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    icon: '🧺',
    name: 'Стиральные машины',
    description: 'Ремонт стиральных машин всех марок. Замена подшипников, насосов, ТЭНов.'
  },
  {
    icon: '❄️',
    name: 'Холодильники',
    description: 'Диагностика и ремонт холодильников. Заправка фреоном, замена компрессора.'
  },
  {
    icon: '🍳',
    name: 'Плиты и духовки',
    description: 'Ремонт электрических и газовых плит. Замена конфорок, термостатов.'
  },
  {
    icon: '🍽',
    name: 'Посудомоечные машины',
    description: 'Ремонт посудомоек. Чистка, замена насосов, устранение протечек.'
  },
  {
    icon: '🌀',
    name: 'Вытяжки',
    description: 'Ремонт и чистка вытяжек. Замена моторов, фильтров.'
  },
  {
    icon: '☕',
    name: 'Мелкая бытовая техника',
    description: 'Ремонт микроволновок, чайников, утюгов и другой мелкой техники.'
  }
]
</script>

<style scoped>
.services {
  background-color: var(--color-bg-medium);
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
}

.service-card {
  background-color: var(--color-bg-light);
  padding: 30px;
  border-radius: 8px;
  border: 1px solid var(--color-border);
  transition: transform 0.3s, border-color 0.3s;
}

.service-card:hover {
  transform: translateY(-5px);
  border-color: var(--color-accent);
}

.service-icon {
  font-size: 3rem;
  margin-bottom: 20px;
}

.service-name {
  font-size: 1.3rem;
  margin-bottom: 15px;
  color: var(--color-text-primary);
}

.service-desc {
  color: var(--color-text-secondary);
  font-size: 0.95rem;
}
</style>
