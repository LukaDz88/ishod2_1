<template>
  <q-page padding>
    <div class="q-pa-md" style="max-width: 400px">
      <q-form class="q-gutter-md">
        <q-input
          filled
          v-model="ime"
          label="Vase ime *"
          hint="Ime"
          lazy-rules
          :rules="[val => (val && val.length > 0) || 'Molimo unesite ime']"
          />
        <q-input
          filled
          v-model="prezime"
          label="Vase prezime *"
          hint="Prezime"
          lazy-rules
          :rules="[val => (val && val.length > 0) || 'Molimo unesite prezime']"
          />

        <div>
          <q-btn 
          label="Spremi" 
          color="primary"
          @click="spremanje" 
          />
        </div>
      </q-form>

    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref('')
const prezime = ref('')

function spremanje(){ 
  console.log(ime.value());
  console.log(prezime.value());
}
</script>
