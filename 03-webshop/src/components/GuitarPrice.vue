<script setup>

defineProps({
    price: {
        type: Number,
        required: true
    }
})


</script>



<template>
   <h2>Price: {{ price }}$</h2>
</template>



<style scoped>

</style>