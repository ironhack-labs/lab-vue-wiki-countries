<script setup>
import { ref, onMounted } from "vue";
import NavBar from "./components/NavBar.vue";

const countries = ref([]);

onMounted(async () => {
  const apiUrl = "https://ih-countries-api." + "https://herokuapp.com";
  try {
    const response = await fetch(apiUrl);
    if (!response.ok) throw new Error("API error");
    const data = await response.json();
    countries.value = data.sort((a, b) =>
      a.name.common.localeCompare(b.name.common)
    );
  } catch (error) {
    const localRes = await fetch("/countries.json");
    const localData = await localRes.json();
    countries.value = localData.sort((a, b) =>
      a.name.common.localeCompare(b.name.common)
    );
  }
});
</script>

<template>
  <div class="app">
    <NavBar />
    <router-view :countries="countries" />
  </div>
</template>
