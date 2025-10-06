<template>
<h1>Requisição</h1>
<table>
    <tr v-for="v in vetor">
        <td>{{ v.userId }}</td>
        <td>{{ v.title }}</td>
    </tr>
</table>
</template>

<script setup>
 const vetor = ref([])

 onMounted(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
    .then(requisicao => requisicao.json())
    .then(postagens => vetor = postagens);

 })
</script>