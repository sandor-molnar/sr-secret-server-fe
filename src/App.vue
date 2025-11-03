<template>
  <div id="app" style="font-family:sans-serif">
    <h1>Secret Server</h1>

    <div>
      <div>
        <GetSecretByHash/>
      </div>
      <hr>
      <div>
        <AddSecret/>
      </div>
    </div>

  </div>
</template>

<script setup lang="ts">
import AddSecret from "./components/AddSecret.vue";
import GetSecretByHash from "./components/GetSecretByHash.vue";
</script>

<style scoped>

</style>