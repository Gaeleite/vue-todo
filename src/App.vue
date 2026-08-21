<template>
  <v-app id="inspire">
    <v-navigation-drawer v-model="drawer" class="animated-drawer" temporary width="280" scrim="rgba(0, 0, 0, 0.32)">
      <v-list-item class="drawer-heading" title="Vue.js" subtitle="Lista de Tarefas"></v-list-item>
      <v-divider></v-divider>
      <v-list density="compact" nav>
        <v-list-item v-for="item in items" 
        :key="item.title" 
        :to="item.to" 
        :prepend-icon="item.icon" 
        :title="item.title" 
        link>
      </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-app-bar color="teal-darken-4" image="https://picsum.photos/id/237/200/300">
        <template v-slot:image>
          <v-img></v-img>
        </template>

        <template v-slot:prepend>
          <v-app-bar-nav-icon aria-label="Abrir menu" @click="drawer = !drawer"></v-app-bar-nav-icon>
          <v-app-bar-title class="application-title"></v-app-bar-title>
        </template>

        <v-app-bar-title>Vue - ToDo</v-app-bar-title>
      </v-app-bar>

      <v-main class="application-main">
        <router-view></router-view>
      </v-main>
    
  </v-app>
</template>

<script>
export default {
    data: () => ({
      drawer: false,
      items: [
        { title: 'Tarefas', icon: 'mdi-view-dashboard', to: '/' },
        { title: 'Sobre', icon: 'mdi-cog', to: '/sobre' },
      ],
    }),
}
</script>

<style>
html,
body,
#app {
  margin: 0;
  min-height: 100%;
  overflow: hidden;
}

.application-bar {
  border-bottom: 1px solid #d7d7d7;
  background: #fafafa !important;
}

.application-title {
  color: #555;
  font-size: 16px;
  font-weight: 400;
}

.application-main {
  min-height: calc(100vh - 48px);
  background: #fff;
}

.drawer-heading { min-height: 64px; }

.animated-drawer {
  transition: transform 320ms cubic-bezier(0.22, 1, 0.36, 1) !important;
}

.v-overlay__scrim {
  transition: opacity 280ms ease !important;
}
</style>