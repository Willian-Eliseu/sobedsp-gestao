<script setup>
import { onMounted, ref } from 'vue';
import Layout from '@/layouts/DefaultLayout.vue';
import { useRouter } from 'vue-router';
import navigationControl from '@/services/navigationControl';
import api from '@/services/api';
import { useSiteStore } from '@/stores/website';

const siteStore = useSiteStore();
const router = useRouter();
const isLive = ref(false);

const verifyLiveEvent = async () => {
    try {
        const response = await api.post('/livestatus/index.php', {
            id: siteStore.tbreadId
        });

        const data = response.data;
        isLive.value = data.live == 1 ? true : false;
    } catch (error) {
        console.log('Erro ao verificar status do evento:', error.message);
    }
}

onMounted(() => {
    //verifica se o evento está ao vivo
    verifyLiveEvent();
});
</script>

<template>
    <Layout>
        <main>
            <section class="bg-default" style="min-height: calc(100dvh - (67px + 56px));">
                <div class="container py-3 py-lg-5">
                    <!-- title -->
                    <div class="row mb-lg-5 mb-3">
                        <div class="col">
                            <!-- <h1 class="text-center mb-3 text-azulescuro fw-bold" v-reveal="'bottom'">SOBED-SP</h1> -->
                            <p class="text-center mb-3 fs-3 fw-bold text-azulescuro" v-reveal="'bottom'">
                                Curso Gestão da Carreira do Endoscopista:
                                <br>
                                Finanças, Temas Legais e Inovação/Produtividade
                            </p>
                        </div>
                    </div>

                    <div class="row g-3 justify-content-center">
                        <div class="col-md-4 d-grid" v-if="isLive">
                            <button class="btn btn-principal rounded-4 p-3 shadow box-size"
                                @click="navigationControl('/live')">
                                <h4 class="text-center">Assista Ao Vivo</h4>
                                <p class="text-center">
                                    O curso será transmitido ao vivo no dia 20 de junho de 2026 a partir das 8h.
                                </p>
                            </button>
                        </div>

                        <div class="col-md-4 d-grid">
                            <button class="btn btn-principal rounded-4 p-3 shadow box-size"
                                @click="navigationControl('/ondemand')">
                                <h4 class="text-center">Assista o material gravado</h4>
                                <p class="text-center">
                                    O material gravado será disponibilizado pelo menos uma semana após a transmissão ao
                                    vivo.
                                </p>
                            </button>
                        </div>

                        <!-- <div class="col-md-4 d-grid d-none">
                            <button class="btn btn-blue p-3 shadow box-size" @click="navigationControl('/certificado')">
                                <h4 class="text-center">Baixe seu Certificado</h4>
                                <p class="text-center">
                                    O certificado estará disponível apenas para os usuários que assistirem o curso
                                    (presencial ou online).
                                </p>
                                <img :src="Filete" alt="" class="w-100">
                            </button>
                        </div> -->
                    </div>
                </div>
            </section>
        </main>
    </Layout>
</template>



<style lang="css" scoped>
.box-size {
    min-height: 200px;
}
</style>