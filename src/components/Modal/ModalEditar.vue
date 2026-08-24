<template>
  <v-dialog v-model="aberto" max-width="460"><v-card><v-card-title>Editar tarefa</v-card-title><v-card-text><v-text-field v-model="titulo" label="Nome da tarefa" variant="outlined" autofocus @keyup.enter="salvar"></v-text-field></v-card-text><v-card-actions><v-spacer></v-spacer><v-btn variant="text" @click="aberto = false">Cancelar</v-btn><v-btn color="primary" variant="flat" @click="salvar">Salvar</v-btn></v-card-actions></v-card></v-dialog>
</template>

<script>
export default {
  name: 'ModalEditar',
  emits: ['editar'],
  props: { tarefa: { type: Object, default: null } },
  data: () => ({ aberto: false, titulo: '' }),
  methods: {
    abrir() {
      this.titulo = this.tarefa?.titulo || '';
      this.aberto = true;
    },
    salvar() {
      const titulo = this.titulo.trim();
      if (!titulo) return;
      this.$emit('editar', { id: this.tarefa.id, titulo });
      this.aberto = false;
    },
  },
}
</script>
