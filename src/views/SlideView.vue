<template>
    <v-container>

        <v-defaults-provider :defaults="{ VBtn: { variant: 'outlined', color: '#eee' } }">
            <v-sheet class="overflow-hidden" max-width="700" rounded="xl">
                <v-carousel v-model="currentIndex" direction="vertical" progress="red" vertical-arrows="left"
                    vertical-delimiters="right" hide-delimiter-background>
                    <v-carousel-item v-for="(item, i) in prodotti" :key="i" :src="item.image" cover></v-carousel-item>

                    <v-overlay :scrim="false"
                        content-class="w-100 h-100 d-flex flex-column align-center justify-space-between pointer-pass-through py-3"
                        contained model-value no-click-animation persistent>
                        <v-scroll-x-transition mode="out-in" appear>
                            <v-sheet :key="currentIndex" rounded="xl" v-if="currentItem">
                                <v-list-item :subtitle="currentItem.price + ' $'" :title="currentItem.title"
                                    class="pa-1 pr-6 ml-3"></v-list-item>
                            </v-sheet>
                        </v-scroll-x-transition>
                        <v-chip :text="`${currentIndex + 1} / ${prodotti.length}`" color="#eee" size="small"
                            variant="flat"></v-chip>
                    </v-overlay>
                </v-carousel>
            </v-sheet>
        </v-defaults-provider>
    </v-container>
</template>
<script>
import axios from 'axios';

export default {
    name: 'SlideView',
    data() {
        return {
            prodotti: [],
            currentIndex: 0
        }
    },
    computed: {
        currentItem() {
            if (this.prodotti.length > 0) {
                return this.prodotti[this.currentIndex] || this.prodotti[0];
            }
            return null;
        }
    },
    methods: {
        async getProdotti() {
            try {
                const response = await axios.get('https://fakestoreapi.com/products');

                this.prodotti = response.data.map(p => ({
                    ...p,
                    show: false
                }));

                console.log("Prodotti caricati:", this.prodotti);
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