<script setup>
import DisneyCharacterCard from '../components/DisneyCharacterCard.vue';
import axios from 'axios';
import { ref } from 'vue';

let characters = ref([]);
let info = ref({
    count: 0,
    totalPages: 0,
    nextPage: null,
    previousPage: null
});

await getCharacters('https://api.disneyapi.dev/character');

async function next() {
    await getCharacters(info.value.nextPage);
}

async function prev() {
    await getCharacters(info.value.previousPage);
}

async function getCharacters(url) {
    let res = await axios.get(url);
    characters.value = res.data.data;
    info.value = res.data.info;
}
</script>
<template>
<div class="is-flex is-justify-content-space-between">
    <button class="button is-primary" @click="prev" :disabled="!info.previousPage">Previous</button>
    <button class="button is-primary" @click="next" :disabled="!info.nextPage">Next</button>
</div>

<div class="columns is-multiline">
    <div class="column is-one-quarter" v-for="character in characters">
        <DisneyCharacterCard :character="character"></DisneyCharacterCard>
    </div>
</div>

<div class="is-flex is-justify-content-space-between">
    <button class="button is-primary" @click="prev" :disabled="!info.previousPage">Previous</button>
    <button class="button is-primary" @click="next" :disabled="!info.nextPage">Next</button>
</div>

</template>