<script setup>
import GuitarImage from './GuitarImage.vue'
import GuitarTitle from './GuitarTitle.vue';
import GuitarDescription from './GuitarDescription.vue';
import GuitarStock from './GuitarStock.vue';
import GuitarRating from './GuitarRating.vue';

defineProps({
    guitar: {
        type: Object,
        required: true
    }
})
</script>



<template>
    <div class="container">
        <div class="lef-column">
            <GuitarImage :title="guitar.title"/>
        </div>
        <div class="right-column">
            <GuitarTitle :title="guitar.title"/>
            <GuitarDescription :description="guitar.description"/>
            <GuitarStock :guitar="guitar"/>
            <GuitarRating :rating="guitar.rating"/>
        </div>
    </div>
</template>



<style scoped>

.container {
    display: flex;
    flex-direction: row;

    margin-bottom: 2rem;
}

.right-column {
    margin-left: 2rem;
    width: 30%;
}

.left-column {
    width: 70%;
}

</style>