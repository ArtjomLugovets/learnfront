<script setup>
import CharacterCard from '../components/CharacterCard.vue';
import axios from 'axios';
import { ref } from 'vue';

let characters = ref([]);
let info = ref({
    count: 0,
    pages: 0,
    next: null,
    prev: null
});

await getCharacters('https://rickandmortyapi.com/api/character');

async function next() {
    await getCharacters(info.value.next);
}

async function prev() {
    await getCharacters(info.value.prev);
}

async function getCharacters(url) {
    let res = await axios.get(url);
    characters.value = res.data.results;
    info.value = res.data.info;
}
</script>
<template>
<div class="is-flex is-justify-content-space-between">
    <button class="button is-primary" @click="prev" :disabled="!info.prev">Previous</button>
    <button class="button is-primary" @click="next" :disabled="!info.next">Next</button>
</div>

<div class="columns is-multiline">
    <div class="column is-one-quarter" v-for="character in characters">
        <CharacterCard :character="character"></CharacterCard>
    </div>
</div>

</template>