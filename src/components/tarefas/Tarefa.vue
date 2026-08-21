<template>
  <v-list v-if="tarefas.length" 
    class="task-list" 
    aria-label="Lista de tarefas">
    <v-list-item 
      v-for="tarefa in tarefas"
      :key="tarefa.id || tarefa.titulo"
      class="task-item"
      :class="{ 'task-completed': tarefa.concluida }"
    >
      
    <template #prepend>
        <v-checkbox-btn v-model="tarefa.concluida" color="primary"></v-checkbox-btn>
    </template>

      <v-list-item-title> {{ tarefa.titulo }} </v-list-item-title>

      <template v-slot:append>
          <TarefaMenu
            :tarefa="tarefa"
            @excluir="$emit('excluir', $event)"
          />
        </template>
      
    </v-list-item>
  </v-list>

</template>

<script>
import TarefaMenu from './TarefaMenu.vue';

export default {
  components: {
    TarefaMenu
  },
  name: 'ListaDeTarefas',
  emits: ['excluir'],
  props: {
    tarefas: {
      type: Array,
      default: () => [],
    },
  },
};
</script>

<style scoped>
.task-list {
  padding: 0;
}

.task-item {
  width: 100%;
  overflow: visible;
  border-bottom: 1px solid #eeeeee;
  transition: background-color 260ms ease, color 260ms ease;
}

.task-item :deep(.v-list-item__prepend),
.task-item :deep(.v-list-item__append) {
  flex-shrink: 0;
}

.task-completed {
  background-color: #B8DEF8;
}

.task-completed .v-list-item-title {
  text-decoration: line-through;
}
</style>