<script setup>
import { ref } from 'vue'
import AvatarPhoto from './AvatarPhoto.vue'

const stack = ['Laravel', 'PHP', 'JavaScript', 'TypeScript', 'Vue.js', 'React', 'Tailwind CSS']
const heroRef = ref(null)

function onMouseMove(e) {
  const rect = heroRef.value.getBoundingClientRect()
  const x = ((e.clientX - rect.left) / rect.width) * 100
  const y = ((e.clientY - rect.top) / rect.height) * 100
  heroRef.value.style.setProperty('--mx', `${x}%`)
  heroRef.value.style.setProperty('--my', `${y}%`)
}
</script>

<template>
  <section class="hero" ref="heroRef" @mousemove="onMouseMove">
    <div class="hero-spotlight" aria-hidden="true"></div>
    <div class="hero-glow" aria-hidden="true"></div>

    <div class="container hero-inner">
      <div class="hero-avatar" v-reveal>
        <AvatarPhoto />
      </div>

      <div class="hero-text">
        <p class="hero-greeting" v-reveal>Olá, eu sou</p>
        <h1 class="hero-name" v-reveal style="transition-delay: 60ms">Anderson Nakamura</h1>
        <h2 class="hero-role" v-reveal style="transition-delay: 120ms">
          Desenvolvedor <span class="highlight">Full Stack</span>
        </h2>
        <p class="hero-desc" v-reveal style="transition-delay: 180ms">
          Construo aplicações completas do zero — da engenharia do sistema
          ao produto final — com <strong>Laravel</strong>, <strong>PHP</strong>,
          <strong>JavaScript</strong>, <strong>TypeScript</strong>,
          <strong>Vue.js</strong> e <strong>React</strong>, sempre com foco em
          código limpo e experiência de uso.
        </p>

        <div class="hero-actions" v-reveal style="transition-delay: 240ms">
          <a href="#projetos" class="btn btn-primary">Ver projetos</a>
          <a href="#contato" class="btn btn-ghost">Entrar em contato</a>
        </div>

        <div class="hero-stack" v-reveal style="transition-delay: 300ms">
          <span v-for="tech in stack" :key="tech" class="stack-pill">{{ tech }}</span>
        </div>
      </div>
    </div>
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
  --mx: 50%;
  --my: 50%;
}

.hero-inner {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 48px;
}

.hero-text {
  flex: 1;
  min-width: 0;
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
  background: linear-gradient(90deg, var(--accent), var(--accent-strong), var(--accent));
  background-size: 200% auto;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: shine 4s linear infinite;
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
  transition: border-color 0.2s ease, color 0.2s ease, transform 0.2s ease;
}

.stack-pill:hover {
  border-color: var(--accent);
  color: var(--accent);
  transform: translateY(-2px);
}

.hero-avatar {
  flex-shrink: 0;
}

.hero-spotlight {
  position: absolute;
  inset: 0;
  background: radial-gradient(
    480px circle at var(--mx) var(--my),
    var(--accent-soft),
    transparent 60%
  );
  pointer-events: none;
  z-index: 0;
  transition: background 0.1s ease;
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
  animation: drift 10s ease-in-out infinite;
}

@keyframes drift {
  0%, 100% {
    transform: translate(0, 0) scale(1);
  }
  50% {
    transform: translate(-30px, 40px) scale(1.1);
  }
}

@keyframes shine {
  to {
    background-position: -200% center;
  }
}

@media (max-width: 900px) {
  .hero-inner {
    flex-direction: column;
    text-align: center;
  }
  .hero-actions,
  .hero-stack {
    justify-content: center;
  }
  .hero-desc {
    margin-left: auto;
    margin-right: auto;
    text-align: left;
  }
}

@media (max-width: 640px) {
  .hero {
    min-height: auto;
    padding-bottom: 60px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .hero-glow,
  .highlight {
    animation: none;
  }
}
</style>
