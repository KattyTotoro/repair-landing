<template>
  <div class="landing-page">
    <Header />
    <main>
      <Hero />
      <Services />
      <Prices />
      <Reviews />
      <Zone />
      <ContactForm />
    </main>
    <Footer />
  </div>
</template>

<script setup>
// Компоненты импортируются автоматически в Nuxt 3/4
</script>

<style>
.landing-page {
  min-height: 100vh;
}

html {
  scroll-behavior: smooth;
}
</style>
