<script setup>
const projects = [
  {
    name: 'JoBee',
    role: 'Desenvolvimento full stack',
    description:
      'Plataforma de recrutamento para trabalhadores Haken no Japão, com fluxo de vagas, candidaturas e gestão de processos de contratação.',
    stack: ['Laravel', 'Livewire', 'MaryUI', 'Sail'],
  },
  {
    name: 'Provi',
    role: 'Desenvolvimento full stack',
    description:
      'SaaS de gestão para pequenas empresas, desenvolvido sob medida para um cliente, com deploy e infraestrutura próprios.',
    stack: ['Laravel', 'Inertia', 'Vue.js', 'VPS'],
  },
  {
    name: 'openSchool',
    role: 'Colaborador open source',
    description:
      'Sistema de gestão escolar open source, contribuindo com features e correções junto à comunidade do projeto.',
    stack: ['Laravel', 'Vue.js', 'Inertia'],
  },
  {
    name: 'Central de Cotações',
    role: 'Desenvolvimento full stack',
    description:
      'Painel que integra APIs de câmbio e cripto, consolidando cotações em tempo real em um só lugar, construído com Node.js e Express.',
    stack: ['Node.js', 'Express', 'EJS'],
    repo: 'https://github.com/nakamuragoes/central-cotacoes',
  },
]
</script>

<template>
  <section id="projetos" class="section">
    <div class="container">
      <span class="section-label" v-reveal>Projetos</span>
      <h2 class="section-title" v-reveal style="transition-delay: 60ms">O que eu venho construindo</h2>
      <p class="section-sub" v-reveal style="transition-delay: 100ms">
        Uma seleção de projetos em que trabalhei, do zero ou em colaboração.
      </p>

      <div class="projects-grid">
        <article
          v-for="(project, i) in projects"
          :key="project.name"
          class="project-card"
          v-reveal
          :style="{ transitionDelay: `${i * 100}ms` }"
        >
          <div class="project-head">
            <h3>{{ project.name }}</h3>
            <span class="project-role">{{ project.role }}</span>
          </div>
          <p class="project-desc">{{ project.description }}</p>
          <div class="project-stack">
            <span v-for="tech in project.stack" :key="tech">{{ tech }}</span>
          </div>
          <a
            v-if="project.repo"
            :href="project.repo"
            target="_blank"
            rel="noopener"
            class="project-repo"
          >
            Ver repositório ↗
          </a>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.project-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 14px;
  transition: transform 0.2s ease, border-color 0.2s ease, background 0.2s ease;
}

.project-card:hover {
  transform: translateY(-4px);
  border-color: var(--accent);
  background: var(--surface-hover);
}

.project-head h3 {
  margin: 0 0 4px;
  font-size: 19px;
  font-weight: 700;
}

.project-role {
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--accent);
}

.project-desc {
  color: var(--text-dim);
  font-size: 14.5px;
  margin: 0;
  flex-grow: 1;
}

.project-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.project-stack span {
  font-family: var(--font-mono);
  font-size: 11.5px;
  color: var(--text-faint);
  border: 1px solid var(--border);
  padding: 4px 10px;
  border-radius: 999px;
}

.project-repo {
  font-size: 13px;
  font-weight: 600;
  color: var(--accent);
  margin-top: 4px;
}

.project-repo:hover {
  text-decoration: underline;
}

@media (max-width: 920px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}
</style>
