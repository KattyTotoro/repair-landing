<template>
  <section id="zone" class="section zone">
    <div class="container">
      <h2 class="section-title">Зона выезда</h2>
      <div class="zone-content">
        <div class="zone-info">
          <p class="zone-text">
            Работаю во всех районах города и пригороде в радиусе 30 км от центра.
            Выезд в отдалённые районы обсуждается индивидуально.
          </p>
          <div class="zone-districts">
            <h3 class="zone-subtitle">Районы обслуживания:</h3>
            <ul class="districts-list">
              <li v-for="district in districts" :key="district">✓ {{ district }}</li>
            </ul>
          </div>
          <div class="zone-time">
            <div class="time-item">
              <span class="time-icon">🕐</span>
              <span>Работаю ежедневно с 8:00 до 22:00</span>
            </div>
            <div class="time-item">
              <span class="time-icon">🚗</span>
              <span>Среднее время прибытия — 2 часа</span>
            </div>
          </div>
        </div>
        <div class="zone-map">
          <div class="map-placeholder">
            <div class="map-icon">📍</div>
            <p>Карта зоны выезда</p>
            <p class="map-note">Радиус 30 км от центра</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const districts = [
  'Центральный',
  'Северный',
  'Южный',
  'Восточный',
  'Западный',
  'Пригород (до 30 км)'
]
</script>

<style scoped>
.zone {
  background-color: var(--color-bg-dark);
}

.zone-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
  align-items: center;
}

.zone-text {
  color: var(--color-text-secondary);
  font-size: 1.1rem;
  margin-bottom: 30px;
}

.zone-subtitle {
  font-size: 1.2rem;
  color: var(--color-text-primary);
  margin-bottom: 15px;
}

.districts-list {
  list-style: none;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 30px;
}

.districts-list li {
  color: var(--color-text-secondary);
}

.zone-time {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.time-item {
  display: flex;
  align-items: center;
  gap: 15px;
  color: var(--color-text-secondary);
}

.time-icon {
  font-size: 1.5rem;
}

.zone-map {
  display: flex;
  justify-content: center;
  align-items: center;
}

.map-placeholder {
  width: 100%;
  max-width: 400px;
  height: 350px;
  background-color: var(--color-bg-light);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 15px;
}

.map-icon {
  font-size: 5rem;
  color: var(--color-accent);
}

.map-placeholder p {
  color: var(--color-text-secondary);
}

.map-note {
  font-size: 0.9rem;
  color: var(--color-text-secondary);
}

@media (max-width: 900px) {
  .zone-content {
    grid-template-columns: 1fr;
  }
  
  .districts-list {
    grid-template-columns: 1fr;
  }
}
</style>
