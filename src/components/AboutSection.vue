<script setup>
const facts = [
  { label: 'Foco', value: 'Full stack: Laravel, Vue.js & React' },
  { label: 'Área', value: 'Sistemas de gestão & SaaS' },
  { label: 'Abordagem', value: 'Da engenharia do sistema ao produto final' },
]
</script>

<template>
  <section id="sobre" class="section">
    <div class="container">
      <span class="section-label" v-reveal>Sobre mim</span>
      <h2 class="section-title" v-reveal style="transition-delay: 60ms">Quem escreve o código</h2>
      <p class="section-sub" v-reveal style="transition-delay: 100ms">
        Um pouco sobre como eu trabalho e no que eu foco no dia a dia.
      </p>

      <div class="about-grid">
        <div class="about-text" v-reveal>
          <p>
            Sou desenvolvedor full stack e construo aplicações completas do
            zero — da engenharia do sistema (modelagem de dados, regras de
            negócio, arquitetura) até a interface final. Trabalho
            principalmente com <strong>Laravel</strong> e <strong>PHP</strong>
            no back-end, e <strong>JavaScript</strong>, <strong>Vue.js</strong>
            e <strong>React</strong> no front-end, com <strong>SQL</strong>
            no dia a dia. Já trabalhei em sistemas de gestão de RH e folha
            de pagamento, plataformas de recrutamento internacional e SaaS
            para pequenas empresas.
          </p>
          <p>
            Gosto de projetos que exigem organizar regras de negócio
            complexas em código simples de manter, e de colaborar em
            projetos open source quando a oportunidade aparece.
          </p>
          <p>
            Antes de migrar pra programação, há 3 anos, passei boa parte da
            carreira em infraestrutura crítica — data centers, redes,
            automação bancária (Bradesco e Santander), ATMs, redes de
            satélite, sistemas de energia (nobreaks) e suporte técnico.
            Essa vivência me deu uma visão sólida de como sistemas
            funcionam na prática, do hardware ao software.
          </p>
        </div>

        <div class="about-facts">
          <div
            v-for="(fact, i) in facts"
            :key="fact.label"
            class="fact-card"
            v-reveal
            :style="{ transitionDelay: `${i * 90}ms` }"
          >
            <span class="fact-label">{{ fact.label }}</span>
            <span class="fact-value">{{ fact.value }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-grid {
  display: grid;
  grid-template-columns: 1.3fr 1fr;
  gap: 48px;
  align-items: start;
}

.about-text p {
  color: var(--text-dim);
  font-size: 16px;
  margin: 0 0 18px;
  text-align: justify;
  text-justify: inter-word;
  hyphens: auto;
}

.about-text strong {
  color: var(--text);
}

.about-facts {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.fact-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 18px 20px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  transition: transform 0.2s ease, border-color 0.2s ease, background 0.2s ease;
}

.fact-card:hover {
  transform: translateX(4px);
  border-color: var(--accent);
  background: var(--surface-hover);
}

.fact-label {
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--text-faint);
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

.fact-value {
  font-weight: 600;
  font-size: 15px;
}

@media (max-width: 760px) {
  .about-grid {
    grid-template-columns: 1fr;
  }
}
</style>
