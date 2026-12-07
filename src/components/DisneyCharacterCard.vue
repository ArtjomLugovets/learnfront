<script setup>
defineProps(['character'])
</script>

<template>
    <div class="card">
        <header class="card-header">
            <p class="card-header-title">{{ character.name }}</p>
        </header>
        <div class="card-image">
            <figure class="image is-4by3">
            <img :src="character.imageUrl" alt="Placeholder image" />
            </figure>
        </div>
        <div class="card-content">
            <div class="content">
                <table>
                    <tbody>
                        <tr>
                            <th>Films</th>
                            <td>{{character.films.length}}</td>
                        </tr>
                        <tr>
                            <th>Short Films</th>
                            <td>{{character.shortFilms.length}}</td>
                        </tr>
                        <tr>
                            <th>TV Shows</th>
                            <td>{{character.tvShows.length}}</td>
                        </tr>
                        <tr>
                            <th>Video Games</th>
                            <td>{{character.videoGames.length}}</td>
                        </tr>
                        <tr>
                            <th>Park Attractions</th>
                            <td>{{character.parkAttractions.length}}</td>
                        </tr>
                        <tr>
                            <th>Allies</th>
                            <td>{{character.allies.length}}</td>
                        </tr>
                        <tr>
                            <th>Enemies</th>
                            <td>{{character.enemies.length}}</td>
                        </tr>

                    </tbody>
                </table>
            </div>
        </div>
    </div>
</template>