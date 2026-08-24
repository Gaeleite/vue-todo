# Foco

Aplicação web de lista de tarefas para organizar o dia com clareza e acompanhar o progresso das atividades. O projeto está disponível no [GitHub](https://github.com/Gaeleite/vue-todo).

## Funcionalidades

- Adicionar tarefas pelo campo de texto ou pressionando `Enter`.
- Marcar tarefas como concluídas e desfazer a conclusão.
- Editar o título de uma tarefa em um modal.
- Excluir tarefas pelo menu de ações.
- Alternar entre os filtros `Todas`, `Pendentes` e `Concluídas`.
- Visualizar o total de tarefas, a quantidade concluída, as pendências e o percentual de progresso.
- Navegar entre o painel de tarefas e a página Sobre por um menu lateral.
- Layout responsivo para desktop e dispositivos móveis.

## Tecnologias

- **Vue 3**: construção da interface com componentes e Options API.
- **Vue Router 4**: navegação entre as páginas sem recarregar o documento.
- **Vuetify 3**: componentes de interface, diálogos, menus, listas, campos e botões.
- **Material Design Icons** (`@mdi/font`): ícones da aplicação.
- **Webfontloader** e **Roboto**: carregamento das fontes utilizadas pelo Vuetify.
- **Vue CLI 5** e **Webpack**: desenvolvimento, build e empacotamento.
- **Babel**: transpilação do JavaScript para os navegadores suportados.
- **ESLint**: análise estática e padronização do código.

## Como executar

### Pré-requisitos

- Node.js 14 ou superior.
- npm 6 ou superior.

### Instalação

Clone o repositório e instale as dependências:

```bash
git clone https://github.com/Gaeleite/vue-todo.git
cd vue-todo
npm install
```

Inicie o servidor de desenvolvimento:

```bash
npm run serve
```

Depois, abra o endereço exibido no terminal, normalmente `http://localhost:8080`.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run serve` | Inicia o servidor de desenvolvimento com hot reload. |
| `npm run build` | Gera os arquivos otimizados para produção em `dist/`. |
| `npm run lint` | Executa o ESLint e aplica correções automáticas quando possível. |

## Estrutura principal

```text
src/
├── App.vue                         # Layout principal e menu lateral
├── main.js                         # Inicialização do Vue, router e Vuetify
├── components/
│   ├── Modal/ModalEditar.vue       # Modal para editar tarefas
│   └── tarefas/                    # Lista, item e menu de ações
├── router/index.js                 # Rotas do painel e da página Sobre
├── view/Tarefas.vue                # Painel e regras da lista de tarefas
└── view/Sobre.vue                  # Página de apresentação do Foco
```

## Escopo atual

Os dados são mantidos no estado da aplicação enquanto a página está aberta. Atualmente não existe integração com API, banco de dados, autenticação ou `localStorage`; por isso, as tarefas retornam ao estado inicial após recarregar a página.

## Licença

Este projeto ainda não possui um arquivo de licença definido.
