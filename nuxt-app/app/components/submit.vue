<template>
  <form @submit="enviarFormulario">
    <input type="submit" value="Enviar">
  </form>
</template>

<script setup>
function enviarFormulario(e) {
  alert('formulário enviado')
  e.preventDefault()
}
</script>

