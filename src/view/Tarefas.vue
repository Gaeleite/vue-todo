<template>
  <div class="tasks-page">
    <h2 class="section-label">Tarefas</h2>
    <v-text-field
      v-model="novaTarefa"
      label="Nova tarefa"
      outlined
      dense
      class="new-task"
      @keyup.enter="adicionarTarefa"
    ></v-text-field>
    <ListaDeTarefas :tarefas="tarefas" @excluir="excluirTarefa" />
  </div>
</template>

<script>
import ListaDeTarefas from '../components/tarefas/ListaDeTarefas.vue';

  export default {
    name: 'TarefasView',
    data() {
      return {
        novaTarefa: '',
        tarefas: [
          { id: 1, titulo: 'Tarefa01', concluida: false },
          { id: 2, titulo: 'Tarefa02', concluida: false },
          { id: 3, titulo: 'aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa', concluida: true },
        ],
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
    },
  }
</script>

<style scoped>
.tasks-page {
  padding-top: 14px;
}

.section-label {
  color: #777;
  font-size: 13px;
  margin: 0 16px 8px;
}

.new-task {
  margin: 0 16px 16px;
}
</style>