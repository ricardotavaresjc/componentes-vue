<template>
  <div class="card">
    <h2>{{ titulo }}</h2>
    <p>{{ mensagem }}</p>
    <button @click="clicado">Clique aqui</button>
  </div>
</template>

<script>
export default {
  name: 'MeuComponente',
  props: {
    titulo: String,
    mensagem: String
  },
  methods: {
    clicado() {
      alert('Componente funcionando! ✅');
    }
  }
}
</script>

<style scoped>
.card {
  border: 2px solid #42b983;
  padding: 20px;
  border-radius: 8px;
  background: #f0f8f5;
}
button {
  background: #42b983;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 4px;
  cursor: pointer;
}
</style>
// Atualização no componente
