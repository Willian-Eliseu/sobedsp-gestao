<script setup>
//apoiadores
import fujifilm from '@/assets/img/apoiadores/fujifilm.png'
import labormed from '@/assets/img/apoiadores/labormed.png'
import sonoscape from '@/assets/img/apoiadores/sonoscape.png'
import smcc from '@/assets/img/apoiadores/smcc.png'

//patrocinadores
import avanos from '@/assets/img/patrocinadores/avanos.png'
import boston from '@/assets/img/patrocinadores/boston.png'
import etamussino from '@/assets/img/patrocinadores/grupo_etamussino.png'
import gfe from '@/assets/img/patrocinadores/gfe.png'
import mediglobe from '@/assets/img/patrocinadores/mediglobe.png'
import promedon from '@/assets/img/patrocinadores/promedon.png'
import scitech from '@/assets/img/patrocinadores/scitech.png'

import { ref } from 'vue'
import { Swiper, SwiperSlide } from 'swiper/vue';
import { Navigation, Pagination, Autoplay } from 'swiper/modules';

import 'swiper/css';
import 'swiper/css/navigation';
import 'swiper/css/pagination';

const patrocinadores = ref([
    avanos, boston, etamussino, gfe, mediglobe, promedon, scitech
])

const apoiadores = ref([
    fujifilm, labormed, sonoscape, smcc
])

const modules = [Navigation, Pagination, Autoplay];
</script>

<template>
    <section>
        <div class="container py-3 py-lg-5">
            <div class="row">
                <div class="col">
                    <h2 class="fw-bold text-center text-default">Patrocinadores</h2>
                </div>
            </div>
            <div class="row mb-3">
                <!-- carrossel de patrocinadores -->
                <div class="col">
                    <swiper :modules="modules" :slides-per-view="1" :space-between="20" :loop="true"
                        :autoplay="{ delay: 5000 }" :navigation="true" :pagination="{ clickable: true }" :breakpoints="{
                            '768': { slidesPerView: 3 },
                            '1024': { slidesPerView: 4 }
                        }" class="pb-5">
                        <swiper-slide v-for="item in patrocinadores" v-reveal="'bottom'" class="align-self-center">
                            <div class="p-3">
                                <img :src="item" alt="Patrocinador" class="w-75 mx-auto d-block">
                            </div>
                        </swiper-slide>
                    </swiper>
                </div>
            </div>
            <div class="row mb-3">
                <div class="col">
                    <h2 class="fw-bold text-center text-default">Apoiadores</h2>
                </div>
            </div>
            <div class="row mb-3">
                <!-- imagem dos apoiadores -->
                <div class="col-6 col-md-4 col-lg-3 mb-3 mb-lg-0 align-self-center"
                    v-for="(apoiador, index) in apoiadores" :key="index" v-reveal="'bottom'">
                    <img :src="apoiador" alt="Apoiador" class="w-75 mx-auto d-block">
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped></style>