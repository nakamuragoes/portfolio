<script setup>
const groups = [
  {
    title: 'Back-end',
    items: ['PHP', 'Laravel', 'Livewire', 'MySQL', 'REST APIs'],
  },
  {
    title: 'Front-end',
    items: ['JavaScript', 'TypeScript', 'Vue.js', 'React', 'Quasar', 'Inertia.js', 'Tailwind CSS'],
  },
  {
    title: 'Ferramentas',
    items: ['Git', 'Docker / Sail', 'Pest / PHPUnit', 'Linux', 'CI básico'],
  },
]
</script>

<template>
  <section id="skills" class="section">
    <div class="container">
      <span class="section-label" v-reveal>Skills</span>
      <h2 class="section-title" v-reveal style="transition-delay: 60ms">Tecnologias que uso</h2>
      <p class="section-sub" v-reveal style="transition-delay: 100ms">
        Ferramentas e linguagens que fazem parte do meu dia a dia.
      </p>

      <div class="skills-grid">
        <div
          v-for="(group, i) in groups"
          :key="group.title"
          class="skills-group"
          v-reveal
          :style="{ transitionDelay: `${i * 100}ms` }"
        >
          <h3>{{ group.title }}</h3>
          <ul>
            <li v-for="item in group.items" :key="item">{{ item }}</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.skills-group {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 24px 26px;
}

.skills-group h3 {
  margin: 0 0 16px;
  font-size: 15px;
  font-family: var(--font-mono);
  color: var(--accent);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.skills-group ul {
  margin: 0;
  padding: 0;
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.skills-group li {
  font-size: 14.5px;
  color: var(--text-dim);
  padding-left: 16px;
  position: relative;
}

.skills-group li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 8px;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--border);
}

@media (max-width: 920px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }
}
</style>
