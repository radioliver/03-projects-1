<script setup>

defineProps({
    rating: {
        type: Number,
        required: true
    }
})


</script>



<template>
    const star = '★';
    const emptyStar = '☆';

    <p>
        <span v-for="n in 5" :key="n">
            {{ n <= rating ? star : emptyStar }}
        </span> 
    </p>
</template>



<style scoped>
.title {
    font-size: 1.5rem;
    font-weight: bold;
}
</style>