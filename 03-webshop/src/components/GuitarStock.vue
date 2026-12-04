<script setup>

defineProps({
    guitar: {
        type: Object,
        required: true
    }
})


</script>



<template>
    <p v-if="guitar.stock > 3" style="color: green;">In stock: {{ guitar.stock }}</p>
    <p v-else-if="guitar.stock < 3 && guitar.stock > 0" style="color: orange;">Only {{ guitar.stock }} left in stock!</p>
    <p v-else style="color: red;">Out of stock</p>
</template>



<style scoped>
p {
    font-size: 1.2rem;
    font-family: sans-serif;
}

</style>