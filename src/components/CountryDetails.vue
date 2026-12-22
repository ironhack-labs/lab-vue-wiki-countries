<script setup>
import { ref, watch } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();
const country = ref(null);

function getFlagUrl(alpha2Code) {
  const base = "https://flagpedia.net" + "/data/flags/icon/72x54/";
  return base + alpha2Code.toLowerCase() + ".png";
}
async function fetchCountryDetails(alpha3Code) {
  if (!alpha3Code) return;
  const apiUrl =
    "https://ih-countries-api." + "https://herokuapp.com" + alpha3Code;

  try {
    const response = await fetch(apiUrl);
    if (!response.ok) throw new Error("API error");
    country.value = await response.json();
  } catch (error) {
    const localRes = await fetch("/countries.json");
    const localData = await localRes.json();
    country.value =
      localData.find((c) => c.alpha3Code === alpha3Code) || null;
  }
}

watch(
  () => route.params.alpha3Code,
  (newCode) => {
    fetchCountryDetails(newCode);
  },
  { immediate: true }
);
</script>

<template>
  <div v-if="country" class="text-center">
    <img
      :src="getFlagUrl(country.alpha2Code)"
      :alt="country.name.common"
      style="width: 150px"
      class="mb-3 border"
    />
    <h1>{{ country.name.common }}</h1>
    <table class="table text-start mt-4">
      <tbody>
        <tr>
          <td style="width: 30%"><strong>Capital</strong></td>
          <td>{{ country.capital ? country.capital[0] : "N/A" }}</td>
        </tr>
        <tr>
          <td><strong>Area</strong></td>
          <td>{{ country.area }} km<sup>2</sup></td>
        </tr>
        <tr>
          <td><strong>Borders</strong></td>
          <td>
            <ul
              v-if="country.borders && country.borders.length"
              class="list-unstyled mb-0"
            >
              <li v-for="borderCode in country.borders" :key="borderCode">
                <router-link :to="`/list/${borderCode}`">
                  {{ borderCode }}
                </router-link>
              </li>
            </ul>
            <span v-else>No bordering countries</span>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
