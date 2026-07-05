<script setup>
import { ref, computed } from 'vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('soma')

const resultado = computed(() => {
  const n1 = numero1.value
  const n2 = numero2.value

  switch (operacao.value) {
    case 'soma':
      return n1 + n2
    case 'subtracao':
      return n1 - n2
    case 'multiplicacao':
      return n1 * n2
    case 'divisao':
      return n2 !== 0 ? n1 / n2 : 'Erro: Divisão por zero'
    default:
      return 0
  }
})
  
</script>

<template>
  <div class="calculadora">
    <h1>Calculadora Aritmética</h1>
  </div>
  <div class="cal">
    <div class="campo">
      <label></label>
      <input type="number" v-model.number="numero1" placeholder="Digite o primeiro número" />
    </div>
    <div class="campo">
      <label></label>
      <select v-model="operacao">
        <option value="soma">Soma (+)</option>
        <option value="subtracao">Subtração (-)</option>
        <option value="multiplicacao">Multiplicação (x)</option>
        <option value="divisao">Divisão (÷)</option>
      </select>
    </div>
    <div class="campo">
      <label></label>
      <input type="number" v-model.number="numero2" placeholder="Digite o segundo número" />
    </div>
    <p>=</p>
    <div class="resultadoFinal">
      <strong>{{ resultado }}</strong> 
    </div>
  </div>


</template>

<style scoped>
  .calculadora {
    max-width: 400px;
    margin: 50px auto;
    padding: 24px;
    border-radius: 12px;
    font-family: Arial, sans-serif;
    background-color: #992e2e;
  }

  h1 {
    text-align: center;
    margin-bottom: 24px;
    color: #fff;
  }

  .cal {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    flex-wrap: wrap;
  }

  .campo,
  .resultadoFinal {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width: 90px;      /* tamanho fixo menor */
    height: 55px;
    box-sizing: border-box;
  }

  label {
    margin-bottom: 4px;
    font-weight: bold;
    color: #34495e;
    font-size: 13px;
  }

  input,
  select {
    width: 100%;
    padding: 8px 4px;
    border: 1px solid #413a3a;
    border-radius: 6px;
    box-sizing: border-box;
    font-size: 14px;
    text-align: center;
  }

  input{
    font-size: 20px;
  }

  .resultadoFinal {
    background: #af1b1b;
    border-radius: 8px;
    font-size: 25px;
    text-align: center;
    padding: 6px;
    width: 100px;
    color:#edf1f5;
  }

  /* Responsividade */
  @media (max-width: 764px) {
    .calculadora {
      max-width: 90%;
      margin: 30px auto;
      padding: 16px;
    }

    .cal {
      flex-direction: column;
      gap: 12px;
    }

    .campo,
    .resultadoFinal {
      width: 100%;
      max-width: 200px;
    }

    input,
    select {
      font-size: 15px;
      padding: 10px;
    }

    h1 {
      font-size: 22px;
    }
  }
</style>
