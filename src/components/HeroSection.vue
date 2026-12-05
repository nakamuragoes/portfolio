<script setup>
const stack = ['Laravel', 'Vue.js', 'Livewire', 'Inertia', 'MySQL', 'Tailwind']
</script>

<template>
  <section class="hero">
    <div class="container hero-inner">
      <p class="hero-greeting">Olá, eu sou</p>
      <h1 class="hero-name">Anderson Nakamura</h1>
      <h2 class="hero-role">
        Desenvolvedor <span class="highlight">Full Stack</span>
      </h2>
      <p class="hero-desc">
        Construo aplicações web completas com <strong>Laravel</strong> e
        <strong>Vue.js</strong> — de sistemas de gestão corporativa a
        plataformas de recrutamento, sempre com foco em código limpo e
        experiência de uso.
      </p>

      <div class="hero-actions">
        <a href="#projetos" class="btn btn-primary">Ver projetos</a>
        <a href="#contato" class="btn btn-ghost">Entrar em contato</a>
      </div>

      <div class="hero-stack">
        <span v-for="tech in stack" :key="tech" class="stack-pill">{{ tech }}</span>
      </div>
    </div>

    <div class="hero-glow" aria-hidden="true"></div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding-top: 72px;
  overflow: hidden;
}

.hero-inner {
  position: relative;
  z-index: 1;
}

.hero-greeting {
  font-family: var(--font-mono);
  color: var(--accent);
  font-size: 15px;
  margin: 0 0 12px;
}

.hero-name {
  font-size: clamp(40px, 7vw, 68px);
  font-weight: 800;
  letter-spacing: -0.03em;
  margin: 0 0 4px;
  line-height: 1.05;
}

.hero-role {
  font-size: clamp(22px, 3.5vw, 30px);
  font-weight: 600;
  color: var(--text-dim);
  margin: 0 0 24px;
}

.highlight {
  color: var(--accent);
}

.hero-desc {
  max-width: 560px;
  color: var(--text-dim);
  font-size: 17px;
  margin: 0 0 36px;
}

.hero-desc strong {
  color: var(--text);
}

.hero-actions {
  display: flex;
  gap: 14px;
  margin-bottom: 56px;
  flex-wrap: wrap;
}

.hero-stack {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.stack-pill {
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--text-faint);
  border: 1px solid var(--border);
  padding: 6px 14px;
  border-radius: 999px;
}

.hero-glow {
  position: absolute;
  top: -20%;
  right: -10%;
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, var(--accent-soft) 0%, transparent 70%);
  pointer-events: none;
  z-index: 0;
}

@media (max-width: 640px) {
  .hero {
    min-height: auto;
    padding-bottom: 60px;
  }
}
</style>
