<template>
  <div class="about-page">
    <div class="about-hero"><span class="about-mark"><v-icon icon="mdi-check-bold"></v-icon></span><p class="eyebrow">SOBRE O FOCO</p><h1>Mais clareza para<br><em>o seu dia.</em></h1><p>Uma lista de tarefas simples, bonita e feita para ajudar você a transformar intenção em ação.</p></div>
    <div class="about-details"><div><v-icon icon="mdi-leaf-outline"></v-icon><h2>Leve por natureza</h2><p>Sem distrações, sem excesso. Apenas o essencial para você manter o ritmo.</p></div><div><v-icon icon="mdi-lightning-bolt-outline"></v-icon><h2>Feito para agir</h2><p>Adicione, conclua e organize suas tarefas em poucos toques.</p></div><div><v-icon icon="mdi-heart-outline"></v-icon><h2>Um passo de cada vez</h2><p>Progresso consistente começa com uma pequena tarefa concluída.</p></div></div>
  </div>
</template>

<script>
export default {
  name: 'SobreView',
}
</script>

<style scoped>
.about-page { width: min(100% - 40px, 960px); margin: 0 auto; padding: 64px 0; color: #25483e; }
.about-hero { max-width: 620px; }.about-mark { display: grid; place-items: center; width: 48px; height: 48px; margin-bottom: 26px; border-radius: 15px; background: #d5eee3; color: #28755d; }.eyebrow { color: #4b9278; font-size: 11px; font-weight: 800; letter-spacing: 2px; margin: 0 0 12px; }.about-page h1 { color: #193c35; font-family: Georgia, serif; font-size: clamp(40px, 6vw, 64px); line-height: 1.05; font-weight: 400; margin: 0; }.about-page h1 em { color: #4c9a7d; font-style: italic; }.about-hero p:last-child { max-width: 470px; color: #7a8983; font-size: 16px; line-height: 1.7; margin-top: 22px; }.about-details { display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; border-top: 1px solid #dbe5df; margin-top: 70px; padding-top: 28px; }.about-details .v-icon { color: #4c9a7d; }.about-details h2 { font-size: 16px; margin: 15px 0 8px; }.about-details p { color: #7a8983; font-size: 13px; line-height: 1.6; margin: 0; }
@media (max-width: 600px) { .about-page { padding-top: 34px; }.about-details { grid-template-columns: 1fr; gap: 22px; margin-top: 45px; } }
</style>
