<template>
  <main>
    <h1>Cadastro de clientes</h1>
    <form>

      <div>
        <label for="nome">Nome completo:</label>
        <input type="text" id="nome" name="nome" required />
      </div>

      <div>
        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required />
      </div>

      <div>
        <label for="telefone">Telefone:</label>
        <input type="tel" id="telefone" name="telefone" required />
      </div>

      <div>
        <label for="endereco">Endereço:</label>
        <input type="text" id="endereco" name="endereco" required />
      </div>

     <div>
        <label for="cpf">CPF:</label>
        <input type="number" id="cpf" name="cpf" required />
      </div>

      <button type="submit">Cadastrar</button>
    </form>
  </main>

  <MeuComponente />

</template>

<script setup>
  import MeuComponente from './components/MeuComponente.vue'
</script>

<style scoped>

  main {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    margin-top: 20px;
    border: 2px solid #000;
    padding: 20px;
    border-radius: 10px;
    background-color: #f9f9f9;
}

  form {
    display: flex;
    flex-direction: column;
    gap: 15px;
    width: 300px;
  }

  label {
    margin-bottom: 5px;
    font-weight: bold;
    display: block;
  }
  input {
    border: 1px solid;
    border-radius: 4px;
    padding: 4px;
    margin: 5px 0;
  }
  button {
    padding: 10px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }

  button:hover {
    background-color: #45a049;
  }
</style>