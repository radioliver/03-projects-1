<script setup>

defineProps({
    stock: {
        type: String,
        required: true
    }
})


</script>



<template>
    <p v-if="stock.stock > 3" style="color: green;">In stock: {{ stock.stock }}</p>
    <p v-else-if="stock.stock > 0" style="color: orange;">Only {{ stock.stock }} left in stock!</p>
    <p v-else style="color: red;">Out of stock</p>
</template>



<style scoped>

</style>