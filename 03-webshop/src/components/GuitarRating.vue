<script setup>

defineProps({
    rating: {
        type: Number,
        required: true
    }
})


</script>



<template>
    <p>
        {{ '★'.repeat(rating) + '☆'.repeat(5 - rating) + ' (' + rating + ')' }}
    </p>
</template>



<style scoped>
.title {
    font-size: 1.5rem;
    font-weight: bold;
}
</style>