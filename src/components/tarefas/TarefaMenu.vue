<template>
  <div class="text-center">
    <v-menu
      open-on-hover
    >
      <template v-slot:activator="{ props }">
        <v-btn  
          v-bind="props" 
          color="grey-lighten-1" 
          icon="mdi-dots-vertical" 
          variant="text"
        ></v-btn>
      </template>

      <v-list>
        <v-list-item
          v-for="(item, index) in items"
          :key="index"
          :value="index"
          :prepend-icon="item.icon"
          @click="executar(item.action)"
        >
          <v-list-item-title>{{ item.title }}</v-list-item-title>
        </v-list-item>
      </v-list>
    </v-menu>

    <div class="modal-editor-activator">
      <ModalEditar ref="modalEditar" :tarefa="tarefa" @editar="$emit('editar', $event)" />
    </div>
  </div>
</template>


<script>
import { nextTick } from 'vue';
import ModalEditar from '../Modal/ModalEditar.vue';

export default {
  name: 'TarefaMenu',
  components: {
    ModalEditar,
  },
  emits: ['excluir', 'editar'],
  props: {
    tarefa: {
      type: Object,
      default: null,
    },
  },
  data() {
    return {
      items: [
        { action: 'editar', icon: 'mdi-pencil', title: 'Editar' },
        { action: 'excluir', icon: 'mdi-trash-can', title: 'Excluir' },
      ],
    };
  },
  methods: {
    async executar(action) {
      if (action === 'excluir') {
        this.$emit('excluir', this.tarefa?.id);
        return;
      }

      await nextTick();
      this.$refs.modalEditar?.abrir();
    },
  },
};
</script>
<style>
.modal-editor-activator {
  display: none;
}
</style>