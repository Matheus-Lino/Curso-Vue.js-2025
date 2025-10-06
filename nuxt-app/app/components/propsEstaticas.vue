<template>
    <props2Estaticas nome="joao" idade="20" :estado="estado" :estados="estados" :clicou="clique"/>
</template>

<script setup>
    import props2Estaticas from './props2Estaticas.vue';
    const estado = ref('São Paulo')
    const estados = ref(['Rio de Janeiro', 'Minas Gerais', 'São Paulo'])
    
    const clique = () => {
        alert('vc clicou, usando props')
    }
</script>