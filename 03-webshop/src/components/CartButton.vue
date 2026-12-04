<script setup>
import { ref } from 'vue';

defineProps({
    guitar: {
        type: Object,
        required: true
    }
})

const count = ref(0);
function handleDecreaseCountClick() {
   if (count.value > 0) {
        count.value --;
    }
}

function handleIncreaseCountClick() {
    count.value ++;
}

function handleCartClick() {
    
    
}

</script>

<template>
    <div class="cart">
        <button  @click="handleDecreaseCountClick()">-</button>
        <input  v-model="count" type="text"/>
        <button @click="handleIncreaseCountClick()">+</button>
        <button class="add-to-cart" @click="handleCartClick()">Add to cart</button>

    </div>
</template>


<style scoped>
button {
    background-color:var(--dark);
    border: var(--light) 1px solid;
    padding: 0.5rem 1rem;
    cursor: pointer;
    color:var(--light)
}
input {
    width: 5ch;
    text-align: center;
    margin: 0 0.5rem;
}
</style>