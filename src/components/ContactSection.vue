<script setup>
const email = 'nakamuragoes@gmail.com'
const github = 'https://github.com/nakamuragoes'
</script>

<template>
  <section id="contato" class="section">
    <div class="container contact-inner">
      <span class="section-label">Contato</span>
      <h2 class="section-title">Vamos conversar?</h2>
      <p class="section-sub">
        Estou aberto a novas oportunidades e colaborações. Me manda uma
        mensagem.
      </p>

      <div class="contact-actions">
        <a :href="`mailto:${email}`" class="btn btn-primary">{{ email }}</a>
        <a :href="github" target="_blank" rel="noopener" class="btn btn-ghost">GitHub</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact-inner {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.contact-inner .section-sub {
  margin-left: auto;
  margin-right: auto;
}

.contact-actions {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
  justify-content: center;
}
</style>
