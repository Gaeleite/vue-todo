<template>
  <div class="tasks-page">
    <header class="page-intro"><div><p class="eyebrow">PAINEL DE HOJE</p><h1>Pequenos passos,<br><em>grandes resultados.</em></h1><p class="intro-copy">Tudo o que precisa fazer, em um só lugar.</p></div><div class="progress-ring"><strong>{{ progresso }}%</strong><span>concluído</span></div></header>
    <section class="summary-grid" aria-label="Resumo das tarefas"><div class="summary-card"><span class="summary-icon green"><v-icon icon="mdi-format-list-checks"></v-icon></span><div><strong>{{ tarefas.length }}</strong><span>Total de tarefas</span></div></div><div class="summary-card"><span class="summary-icon blue"><v-icon icon="mdi-check-circle-outline"></v-icon></span><div><strong>{{ concluidas }}</strong><span>Concluídas</span></div></div><div class="summary-card"><span class="summary-icon amber"><v-icon icon="mdi-clock-outline"></v-icon></span><div><strong>{{ pendentes }}</strong><span>Pendentes</span></div></div></section>
    <section class="task-section"><div class="section-heading"><div><h2>Minhas tarefas</h2><span>{{ pendentes ? 'Vamos avançar no que importa.' : 'Tudo em dia por aqui.' }}</span></div><v-btn class="filter-button" variant="text" :class="{ active: filtro !== 'todas' }" @click="alternarFiltro"><v-icon start icon="mdi-filter-variant"></v-icon>{{ filtroTexto }}</v-btn></div><div class="new-task-row"><v-text-field v-model="novaTarefa" placeholder="O que precisa ser feito?" prepend-inner-icon="mdi-plus" variant="solo" hide-details @keyup.enter="adicionarTarefa"></v-text-field><v-btn color="primary" height="48" class="add-button" @click="adicionarTarefa">Adicionar</v-btn></div><ListaDeTarefas :tarefas="tarefasVisiveis" @excluir="excluirTarefa" @editar="editarTarefa" /><div v-if="!tarefasVisiveis.length" class="empty-state"><v-icon icon="mdi-sparkles-outline" size="38"></v-icon><strong>{{ filtro === 'todas' ? 'Sua lista está tranquila.' : 'Nada por aqui.' }}</strong><span>{{ filtro === 'todas' ? 'Adicione uma tarefa para começar.' : 'Tente mudar o filtro.' }}</span></div></section>
  </div>
</template>

<script>
import ListaDeTarefas from '../components/tarefas/Tarefa.vue';

  export default {
    name: 'TarefasView',
    data() {
      return {
        novaTarefa: '',
        tarefas: [
          { id: 1, titulo: 'Planejar as prioridades da semana', concluida: false },
          { id: 2, titulo: 'Responder mensagens importantes', concluida: false },
          { id: 3, titulo: 'Organizar a mesa de trabalho', concluida: true },
        ],
        filtro: 'todas',
      };
    },
    components: {
      ListaDeTarefas
    },
    methods: {
      adicionarTarefa() {
        const titulo = this.novaTarefa.trim();
        if (!titulo) return;
        this.tarefas.push({ id: Date.now(), titulo, concluida: false });
        this.novaTarefa = '';
      },
      excluirTarefa(id) {
        this.tarefas = this.tarefas.filter((tarefa) => tarefa.id !== id);
      },
      editarTarefa({ id, titulo }) { const tarefa = this.tarefas.find((item) => item.id === id); if (tarefa) tarefa.titulo = titulo; },
      alternarFiltro() {
        if (this.filtro === 'todas') this.filtro = 'pendentes';
        else if (this.filtro === 'pendentes') this.filtro = 'concluidas';
        else this.filtro = 'todas';
      },
    },
    computed: {
      concluidas() { return this.tarefas.filter((tarefa) => tarefa.concluida).length; },
      pendentes() { return this.tarefas.length - this.concluidas; },
      progresso() { return this.tarefas.length ? Math.round((this.concluidas / this.tarefas.length) * 100) : 0; },
      tarefasVisiveis() { return this.tarefas.filter((tarefa) => this.filtro === 'todas' || (this.filtro === 'pendentes' ? !tarefa.concluida : tarefa.concluida)); },
      filtroTexto() {
        if (this.filtro === 'todas') return 'Todas';
        if (this.filtro === 'pendentes') return 'Pendentes';
        return 'Concluídas';
      },
      today() { return new Intl.DateTimeFormat('pt-BR', { dateStyle: 'full' }).format(new Date()); },
    },
  }
</script>

<style scoped>
.tasks-page { width: min(100% - 40px, 960px); margin: 0 auto; padding: 48px 0 64px; }
.page-intro { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 34px; }.eyebrow { color: #193c35; font-size: 11px; font-weight: 800; letter-spacing: 2px; margin: 0 0 12px; } h1 { color: #193c35; font-family: Georgia, serif; font-size: clamp(34px, 5vw, 54px); line-height: 1.06; font-weight: 400; margin: 0; } h1 em { color: #1e5b43; font-style: italic; }.intro-copy { color: #40534b; margin: 14px 0 0; }.progress-ring { width: 96px; height: 96px; border: 7px solid #d7eee4; border-top-color: #1e5b43; border-radius: 50%; display: grid; place-content: center; text-align: center; transform: rotate(25deg); }.progress-ring strong, .progress-ring span { transform: rotate(-25deg); display: block; }.progress-ring strong { color: #28664f; font-size: 20px; }.progress-ring span { color: #40534b; font-size: 10px; margin-top: 1px; }.summary-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-bottom: 38px; }.summary-card { display: flex; align-items: center; gap: 13px; padding: 17px; border: 1px solid #e1e9e4; border-radius: 14px; background: rgba(255,255,255,.72); }.summary-card strong, .summary-card span { display: block; }.summary-card strong { color: #25483e; font-size: 24px; }.summary-card span:last-child { color: #40534b; font-size: 12px; }.summary-icon { display: grid; place-items: center; width: 38px; height: 38px; border-radius: 10px; }.summary-icon.green { background: #e0f2e9; color: #193c35; }.summary-icon.blue { background: #e2edf6; color: #285d84; }.summary-icon.amber { background: #fff0d4; color: #765014; }.task-section { border-top: 1px solid #dbe5df; padding-top: 25px; }.section-heading { display: flex; justify-content: space-between; align-items: center; margin-bottom: 18px; }.section-heading h2 { color: #25483e; font-size: 22px; margin: 0 0 4px; }.section-heading span { color: #40534b; font-size: 13px; }.filter-button { color: #40534b !important; text-transform: none; }.filter-button.active { color: #193c35 !important; }.new-task-row { display: flex; gap: 10px; margin-bottom: 14px; }.new-task-row .v-text-field { background: #fff; border-radius: 10px; }.add-button { text-transform: none; border-radius: 9px; font-weight: 700; padding: 0 22px; }.empty-state { display: grid; justify-items: center; gap: 5px; padding: 42px; color: #40534b; }.empty-state strong { color: #41675a; }.empty-state .v-icon { color: #193c35; }
@media (max-width: 600px) { .tasks-page { width: min(100% - 28px, 960px); padding-top: 28px; }.page-intro { align-items: center; }.progress-ring { width: 78px; height: 78px; }.summary-grid { gap: 8px; }.summary-card { padding: 11px 8px; gap: 7px; }.summary-icon { width: 30px; height: 30px; }.summary-card strong { font-size: 19px; }.summary-card span:last-child { font-size: 10px; }.new-task-row { display: block; }.add-button { width: 100%; margin-top: 8px; } }
</style>