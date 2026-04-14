<template>
  <v-container>
    <v-row class="mb-16">
      <v-col cols="12" sm="6" md="4" lg="3" v-for="prodotto in prodotti" :key="prodotto.id">
        <v-card class="mx-auto" max-width="344">
          <v-img :src="prodotto.image" cover height="300px"></v-img>

          <v-card-title>
            {{ prodotto.title }}
          </v-card-title>

          <v-card-subtitle>
            {{ prodotto.category }} - {{ prodotto.rating.rate }} / 5 - {{ prodotto.price }} $
          </v-card-subtitle>

          <v-card-actions>
            <v-icon>mdi-information</v-icon> Info

            <v-spacer></v-spacer>

            <v-btn :icon="prodotto.show ? 'mdi-chevron-up' : 'mdi-chevron-down'"
              @click="prodotto.show = !prodotto.show"></v-btn>
          </v-card-actions>

          <v-expand-transition>
            <div v-show="prodotto.show">
              <v-divider></v-divider>

              <v-card-text>
                {{ prodotto.description }}
              </v-card-text>
            </div>
          </v-expand-transition>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
import axios from 'axios';

export default {
  name: 'HomeView',
  data() {
    return {
      prodotti: [],
      // La variabile "show" globale è stata rimossa perché ora è interna a ogni prodotto
    }
  },
  methods: {
    async getProdotti() {
      try {
        const response = await axios.get('https://fakestoreapi.com/products');

        /* Trasformiamo l'array che arriva dall'API:
           per ogni oggetto (p), creiamo un nuovo oggetto che contiene tutte le 
           proprietà originali (...p) più la nuova proprietà 'show' impostata a false.
        */
        this.prodotti = response.data.map(p => ({
          ...p,
          show: false
        }));

        console.log("Prodotti caricati con stato show indipendente:", this.prodotti);
      } catch (error) {
        console.error("Errore durante l'importazione dei prodotti:", error);
      }
    }
  },
  mounted() {
    this.getProdotti();
  },
}
</script>