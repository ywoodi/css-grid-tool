<script setup>
import codeBlock from './components/codeBlock.vue';

let generatedHtml = `
    <main class="panel large">
      <h1>CSS Grider</h1>
      <div class="background">
        <button>Toggle Desktop</button>
        <button>Toggle Mobile</button>
      </div>
    </main>`;
let generatedCss = `
.panel {
  border-radius: 8px;
  margin: 5px;
  padding: 15px;
  width: 15vw;
  height: 100vh;
}
`;
</script>

<template>
  <div class="container">
    <aside class="panel background">
      <h2>Settings</h2>
    </aside>
    <main class="panel large">
      <h1>CSS Grider</h1>
      <div class="background">
        <button>Toggle Desktop</button>
        <button>Toggle Mobile</button>
      </div>
    </main>

    <aside class="panel background">
      <h2>Export</h2>
      <h5>HTML</h5>
      <codeBlock :code="generatedHtml" language="xml"></codeBlock>
      <h5>CSS</h5>
      <codeBlock :code="generatedCss" language="css"></codeBlock>
    </aside>
  </div>
</template>

<style scoped>
.panel {
  border-radius: 8px;
  margin: 5px;
  padding: 15px;
  width: 15vw;
  height: 100vh;
}

.background {
  background-color: var(--background-light);
}
main {
  width: 70vw;
}

.panel.large {
  width: 70vw;
}

.code-area {
  margin: 5px;
  padding: 10px;
  background-color: var(--background);
  border: 1px solid rebeccapurple;
  height: 10vh;
}

.container {
  display: flex;
}
</style>
