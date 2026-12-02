<script setup>

defineProps({
    title: {
        type: String,
        required: true
    }
})


</script>



<template>
    <h3>{{ title }}</h3>
</template>



<style scoped>
.title {
    font-size: 1.5rem;
    font-weight: bold;
}
</style>