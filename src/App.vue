<script setup>
let calculadora = [
  ['7', '8', '9'],
  ['4', '5', '6'],
  ['1', '2', '3'],
  ['0', '+', '-'],
]
/*
let numero = 0
let numero2 = 0
function sumar() {
  numero + numero2
}

function restar() {
  numero - numero2
}
  */
</script>

<template>
  <div>
    Calculadora
    <div v-for="fila in calculadora" :key="fila">
      <button v-for="orden in fila" :key="orden">{{ orden }}</button>
    </div>
  </div>
</template>

<style scoped></style>
