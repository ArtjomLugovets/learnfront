<script setup>
import CharacterCard from '../components/CharacterCard.vue';
import axios from 'axios';
import { ref } from 'vue';

let characters = ref([]);

let res = await axios.get('https://rickandmortyapi.com/api/character');
characters.value = res.data.results;

async function next() {
    res = await axios.get(res.data.info.next);
    characters.value = res.data.results;
}
</script>
<template>
<button class="button is-primary" @click="next">Next</button>
<div class="columns is-multiline">
    <div class="column is-one-quarter" v-for="character in characters">
        <CharacterCard :character="character"></CharacterCard>
    </div>
</div>

</template>