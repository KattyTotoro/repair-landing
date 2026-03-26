<template>
  <section id="reviews" class="section reviews">
    <div class="container">
      <h2 class="section-title">Отзывы клиентов</h2>
      <div class="reviews-grid">
        <div class="review-card" v-for="review in reviews" :key="review.id">
          <div class="review-header">
            <div class="review-avatar">{{ review.avatar }}</div>
            <div class="review-info">
              <div class="review-name">{{ review.name }}</div>
              <div class="review-service">{{ review.service }}</div>
            </div>
            <div class="review-rating">{{ review.rating }}</div>
          </div>
          <p class="review-text">"{{ review.text }}"</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const reviews = [
  {
    id: 1,
    avatar: '👨',
    name: 'Александр Петров',
    service: 'Ремонт стиральной машины',
    rating: '★★★★★',
    text: 'Мастер приехал через 2 часа после звонка. Быстро нашёл неисправность, заменил насос. Стиралка работает как новая! Цены адекватные.'
  },
  {
    id: 2,
    avatar: '👩',
    name: 'Елена Смирнова',
    service: 'Ремонт холодильника',
    rating: '★★★★★',
    text: 'Холодильник перестал морозить. Мастер заправил фреоном, заменил уплотнитель. Всё работает отлично. Рекомендую!'
  },
  {
    id: 3,
    avatar: '👴',
    name: 'Виктор Иванович',
    service: 'Ремонт плиты',
    rating: '★★★★★',
    text: 'Духовка не держала температуру. Мастер заменил термостат, всё заработало. Профессиональный подход, гарантия.'
  },
  {
    id: 4,
    avatar: '👵',
    name: 'Мария Николаевна',
    service: 'Ремонт посудомойки',
    rating: '★★★★★',
    text: 'Посудомойка не сливала воду. Приехал в тот же день, прочистил, заменил насос. Работает прекрасно. Спасибо!'
  },
  {
    id: 5,
    avatar: '👨‍🦱',
    name: 'Дмитрий К.',
    service: 'Ремонт стиральной машины',
    rating: '★★★★★',
    text: 'Стиралка сильно вибрировала и шумела. Мастер заменил подшипники. Теперь работает тихо. Качеством доволен.'
  },
  {
    id: 6,
    avatar: '👩‍🦰',
    name: 'Ольга Васильева',
    service: 'Ремонт микроволновки',
    rating: '★★★★☆',
    text: 'Микроволновка не грела. Заменили магнетрон. Всё работает. Единственное — пришлось ждать запчасть 2 дня.'
  }
]
</script>

<style scoped>
.reviews {
  background-color: var(--color-bg-medium);
}

.reviews-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
}

.review-card {
  background-color: var(--color-bg-light);
  padding: 25px;
  border-radius: 8px;
  border: 1px solid var(--color-border);
}

.review-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 15px;
}

.review-avatar {
  font-size: 3rem;
  width: 60px;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--color-bg-medium);
  border-radius: 50%;
}

.review-info {
  flex: 1;
}

.review-name {
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: 5px;
}

.review-service {
  font-size: 0.85rem;
  color: var(--color-text-secondary);
}

.review-rating {
  color: #ffd700;
  font-size: 1.1rem;
}

.review-text {
  color: var(--color-text-secondary);
  font-style: italic;
  line-height: 1.7;
}

@media (max-width: 600px) {
  .reviews-grid {
    grid-template-columns: 1fr;
  }
}
</style>
