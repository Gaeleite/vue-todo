<template>
  <v-app id="inspire">
    <v-navigation-drawer v-model="drawer" class="animated-drawer" temporary width="286" scrim="rgba(18, 28, 38, 0.42)">
      <div class="drawer-brand"><div class="brand-mark"><v-icon icon="mdi-check-bold" size="18"></v-icon></div><div><strong>Foco</strong><span>organize o seu dia</span></div></div>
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

    <v-app-bar class="application-bar" elevation="0">
        <template v-slot:prepend>
          <v-app-bar-nav-icon aria-label="Abrir menu" @click="drawer = !drawer"></v-app-bar-nav-icon>
        </template>
        <v-app-bar-title class="application-title">Foco</v-app-bar-title>
        <template v-slot:append><div class="date-label">{{ today }}</div></template>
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
  background: #f5f7f4;
}

.application-bar {
  border-bottom: 1px solid #dde5df;
  background: #fbfcfa !important;
}

.application-title {
  color: #193c35;
  font-size: 20px;
  font-weight: 700;
}
.date-label { color: #71827d; font-size: 13px; margin-right: 18px; }

.application-main {
  min-height: calc(100vh - 48px);
  background: #f5f7f4;
}

.drawer-brand { display: flex; align-items: center; gap: 12px; padding: 24px 20px; color: #193c35; }
.drawer-brand strong, .drawer-brand span { display: block; }
.drawer-brand strong { font-family: Georgia, serif; font-size: 21px; }
.drawer-brand span { color: #7b8a84; font-size: 11px; margin-top: 2px; }
.brand-mark { display: grid; place-items: center; width: 36px; height: 36px; border-radius: 11px; background: #d5eee3; color: #28755d; }
.v-navigation-drawer { background: #fbfcfa !important; }

.animated-drawer {
  transition: transform 320ms cubic-bezier(0.22, 1, 0.36, 1) !important;
}

.v-overlay__scrim {
  transition: opacity 280ms ease !important;
}
</style>