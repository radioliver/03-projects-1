<script setup>

defineProps({
    description: {
        type: String,
        required: true
    }
})


</script>



<template>
    <p>{{ description }}</p>
</template>



<style scoped>
.description {
    font-size: 1rem;
    color: #666;
}
</style>