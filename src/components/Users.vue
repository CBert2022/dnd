<script setup>
import { ref, onMounted } from "vue";

let user = ref(null);

function showUsers() {
  fetch("https://jsonplaceholder.typicode.com/users/1")
    .then((response) => response.json())
    .then((json) => {
      console.log(json);
      user.value = json;
    });
}

onMounted(() => {
  showUsers();
});
</script>

<template>
  <div class="mt-1 border border border-gray-400">
    <!-- Render the reactive user data once it loads -->
    <h3 class="border-b">Player</h3>
    <pre v-if="user">Name: {{ user.name }}</pre>
    <pre v-if="user">Username: {{ user.username }}</pre>
    <pre v-if="user">City: {{ user.address.city }}</pre>
    <p v-else>Loading user data...</p>
  </div>
</template>
