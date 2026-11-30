<script setup>
import RouterTabs from './components/RouterTabs.vue';

</script>

<template>
  <RouterTabs></RouterTabs>
  <Suspense>
    <div class="container content mt-3">
      <RouterView />
    </div>
  </Suspense>
</template>

<style></style>