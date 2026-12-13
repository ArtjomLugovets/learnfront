<script setup>
import DisneyCharacterCard from '../components/DisneyCharacterCard.vue';
import axios from 'axios';
import { computed, ref } from 'vue';

let characters = ref([]);
let searchName = ref('');
let filteredCharacters = computed(() => {
    const lowerSearch = searchName.value.trim().toLowerCase();
    return characters.value.filter(character =>
        character.name.toLowerCase().includes(lowerSearch)
    );
});
let error = ref('');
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
    error.value = '';

    try {
        let res = await axios.get(url);
        characters.value = res.data.data;
        info.value = res.data.info;
    } catch (err) {
        console.error(err);
        error.value = 'Could not load Disney characters. Please try again.';
    }
}
</script>
<template>
    <div v-if="error" class="notification is-danger">
        {{ error }}
    </div>

    <div class="is-flex is-justify-content-space-between">
        <button class="button is-primary" @click="prev" :disabled="!info.previousPage">Previous</button>
        <button class="button is-primary" @click="next" :disabled="!info.nextPage">Next</button>
    </div>

    <div class="field mt-4">
        <label class="label">Search by Name</label>
        <div class="control">
            <input id="search" class="input" type="search" v-model="searchName" placeholder="Enter a character name">
        </div>
    </div>

    <div class="columns is-multiline">
        <div class="column is-one-quarter" v-for="character in filteredCharacters" :key="character._id">
            <DisneyCharacterCard :character="character"></DisneyCharacterCard>
        </div>
    </div>

    <p v-if="filteredCharacters.length === 0" class="has-text-centered mt-4">No characters found.</p>

    <div class="is-flex is-justify-content-space-between">
        <button class="button is-primary" @click="prev" :disabled="!info.previousPage">Previous</button>
        <button class="button is-primary" @click="next" :disabled="!info.nextPage">Next</button>
    </div>

</template>