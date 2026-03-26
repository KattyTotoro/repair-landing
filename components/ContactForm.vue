<template>
  <section id="contact" class="section contact">
    <div class="container">
      <h2 class="section-title">Оставить заявку</h2>
      <div class="contact-content">
        <div class="contact-info">
          <h3 class="contact-subtitle">Свяжитесь со мной</h3>
          <p class="contact-text">
            Заполните форму и я перезвоню вам в течение 15 минут для уточнения деталей.
          </p>
          <div class="contact-details">
            <div class="contact-item">
              <span class="contact-icon">📞</span>
              <a href="tel:+79991234567">+7 (999) 123-45-67</a>
            </div>
            <div class="contact-item">
              <span class="contact-icon">✉</span>
              <a href="mailto:master@repair.ru">master@repair.ru</a>
            </div>
            <div class="contact-item">
              <span class="contact-icon">💬</span>
              <span>WhatsApp, Telegram, Viber</span>
            </div>
          </div>
        </div>
        <form class="contact-form" @submit.prevent="submitForm">
          <div class="form-group">
            <label for="name">Ваше имя</label>
            <input 
              type="text" 
              id="name" 
              v-model="form.name" 
              placeholder="Иван"
              required
            />
          </div>
          <div class="form-group">
            <label for="phone">Телефон</label>
            <input 
              type="tel" 
              id="phone" 
              v-model="form.phone" 
              placeholder="+7 (___) ___-__-__"
              required
            />
          </div>
          <div class="form-group">
            <label for="service">Тип техники</label>
            <select id="service" v-model="form.service">
              <option value="">Выберите из списка</option>
              <option value="washing">Стиральная машина</option>
              <option value="fridge">Холодильник</option>
              <option value="stove">Плита / Духовка</option>
              <option value="dishwasher">Посудомоечная машина</option>
              <option value="hood">Вытяжка</option>
              <option value="other">Другое</option>
            </select>
          </div>
          <div class="form-group">
            <label for="message">Описание проблемы</label>
            <textarea 
              id="message" 
              v-model="form.message" 
              rows="4"
              placeholder="Опишите, что случилось..."
            ></textarea>
          </div>
          <button type="submit" class="btn btn-submit">
            {{ submitting ? 'Отправка...' : 'Отправить заявку' }}
          </button>
          <p v-if="submitted" class="form-success">
            ✓ Заявка отправлена! Я скоро свяжусь с вами.
          </p>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
const form = ref({
  name: '',
  phone: '',
  service: '',
  message: ''
})

const submitting = ref(false)
const submitted = ref(false)

const submitForm = () => {
  submitting.value = true
  
  // Имитация отправки формы
  setTimeout(() => {
    submitting.value = false
    submitted.value = true
    form.value = { name: '', phone: '', service: '', message: '' }
    
    setTimeout(() => {
      submitted.value = false
    }, 5000)
  }, 1000)
}
</script>

<style scoped>
.contact {
  background-color: var(--color-bg-medium);
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
}

.contact-subtitle {
  font-size: 1.5rem;
  color: var(--color-text-primary);
  margin-bottom: 15px;
}

.contact-text {
  color: var(--color-text-secondary);
  margin-bottom: 30px;
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 15px;
  color: var(--color-text-secondary);
}

.contact-icon {
  font-size: 1.5rem;
}

.contact-item a {
  color: var(--color-text-primary);
}

.contact-form {
  background-color: var(--color-bg-light);
  padding: 30px;
  border-radius: 8px;
  border: 1px solid var(--color-border);
}

.form-group {
  margin-bottom: 20px;
}

.btn-submit {
  width: 100%;
  padding: 16px;
  font-size: 1rem;
}

.form-success {
  margin-top: 15px;
  color: #4caf50;
  text-align: center;
}

@media (max-width: 900px) {
  .contact-content {
    grid-template-columns: 1fr;
  }
}
</style>
