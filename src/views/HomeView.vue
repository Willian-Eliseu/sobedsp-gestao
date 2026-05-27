<script setup>
import Layout from '@/layouts/DefaultLayout.vue'
import router from '@/router';
import ApoioComponent from '@/components/ApoioComponent.vue';

// -- COMISSÃO ORGANIZADORA --
import MarcosLera from '@/assets/img/marcosLera.png';
import RodrigoAzevedo from '@/assets/img/rodrigoAzevedo.png';
import AndersonFreitas from '@/assets/img/andersonFreitas.png';
import RicardoTedeschi from '@/assets/img/ricardoTedeschi.png';
import BrunoFalascina from '@/assets/img/brunoFalascina.png';

// -- PARTICIPANTES --
import JoseOlympio from '@/assets/img/joseOlympio.png';
import MarunCury from '@/assets/img/marunCury.png';
import JuliaLazaro from '@/assets/img/juliaLazaro.png';
import LucasSelingardi from '@/assets/img/lucasSelingardi.png';
import FlavioEjima from '@/assets/img/flavioEjima.png';
import LaisAquino from '@/assets/img/laisAquino.png';
import FillipeLoures from '@/assets/img/fillipeLoures.png';
import MarceloCamargo from '@/assets/img/marceloCamargo.png';
import GlaucioSouza from '@/assets/img/glaucioSouza.png';

const comissao = [
    {
        id: 1,
        nome: 'Dr. Marcos Eduardo Lera',
        foto: MarcosLera
    },
    {
        id: 2,
        nome: 'Dr. Rodrigo Azevedo',
        foto: RodrigoAzevedo
    },
    {
        id: 3,
        nome: 'Dr. Anderson Freitas',
        foto: AndersonFreitas
    },
    {
        id: 4,
        nome: 'Dr. Ricardo Tedeschi',
        foto: RicardoTedeschi
    },
    {
        id: 5,
        nome: 'Dr. Bruno Falascina',
        foto: BrunoFalascina
    }
];

const participantes = [
    {
        id: 1,
        nome: 'Dr. José Olympio Meirelles',
        ocupacao: 'Presidente da SOBED-SP',
        foto: JoseOlympio
    },
    {
        id: 2,
        nome: 'Dr. Marun David Cury',
        ocupacao: 'Diretor de Defesa Profissional adjunto - APM',
        foto: MarunCury
    },
    {
        id: 3,
        nome: 'Dra. Julia Castilho Lazaro',
        ocupacao: 'MITFOKUS',
        foto: JuliaLazaro
    },
    {
        id: 4,
        nome: 'Dr. Lucas Selingardi',
        ocupacao: 'Advogado da SMCC',
        foto: LucasSelingardi
    },
    {
        id: 5,
        nome: 'Dr. Flávio Ejima',
        ocupacao: 'Ex presidente da SOBED',
        foto: FlavioEjima
    },
    {
        id: 6,
        nome: 'Lais Aquino',
        ocupacao: 'Executiva de IA - IBM',
        foto: LaisAquino
    },
    {
        id: 7,
        nome: 'Dr. Fillipe Loures',
        ocupacao: 'Voa Health',
        foto: FillipeLoures
    },
    {
        id: 8,
        nome: 'Dr. Marcelo Amade Camargo',
        ocupacao: 'Vice-presidente da SMCC',
        foto: MarceloCamargo
    },
    {
        id: 9,
        nome: 'Dr. Glaucio Nóbrega Souza',
        ocupacao: 'Médico gastroenterologista',
        foto: GlaucioSouza
    }
];
</script>

<template>
    <Layout>
        <main>
            <!-- hero -->
            <section class="" @click="router.push({ name: 'cadastro' })" v-reveal="'bottom'" role="button">
                <picture>
                    <source media="(min-width: 768px)" srcset="@/assets/img/hero.png" type="image/webp" class="w-100">
                    <img src="@/assets/img/hero_mobile.png" alt="Banner do site" class="img-fluid w-100">
                </picture>
            </section>

            <!-- sobre -->
            <section id="sobre">
                <div class="container py-3 py-lg-5 text-azulescuro">
                    <div class="row">
                        <h2 class="fw-bold" v-reveal="'bottom'">
                            SOBRE
                        </h2>
                        <p class="fs-5" v-reveal="'bottom'">
                            O curso <b>Gestão da Carreira do Endoscopista: Finanças, Temas Legais e
                                Inovação/Produtividade</b>
                            é o espaço ideal para endoscopistas que desejam profissionalizar sua carreira com foco em
                            três pilares: finanças, segurança jurídica e inovação.
                        </p>
                        <p class="fs-5" v-reveal="'bottom'">
                            O evento acontecerá no dia <b>20 de junho, às 8h</b>, na Sociedade de Medicina e
                            Cirurgia de
                            Campinas, em formato <b>presencial com transmissão online</b>.
                        </p>
                        <p class="fs-5" v-reveal="'bottom'">
                            Com palestras objetivas e debates práticos, você vai aprender a otimizar seus ganhos, evitar
                            riscos legais e utilizar a tecnologia a seu favor. Participe e descubra como crescer com
                            mais confiança e eficiência!
                        </p>
                    </div>
                </div>
            </section>

            <!-- participantes -->
            <section class="bg-participantes" id="participantes">
                <div class="container py-3 py-lg-5 text-light">
                    <div class="row">
                        <div class="col-lg-8 mx-auto">
                            <div class="row">
                                <div class="col-12" v-reveal="'bottom'">
                                    <h2 class="fw-bold text-center">COMISSÃO ORGANIZADORA</h2>
                                    <hr class="border border-light">
                                </div>
                            </div>
                            <div class="row justify-content-center mb-3">
                                <div class="col-6 col-md-4 col-lg-4" v-for="participante in comissao"
                                    :key="participante.id" v-reveal="'bottom'">
                                    <div class="p-3">
                                        <img :src="participante.foto" class="w-100 rounded-4" :alt="participante.nome">
                                        <p class="text-center fs-5">
                                            <b>{{ participante.nome }}</b>
                                        </p>
                                    </div>
                                </div>
                            </div>
                            <div class="row">
                                <div class="col-12" v-reveal="'bottom'">
                                    <h2 class="fw-bold text-center">PARTICIPANTES</h2>
                                    <hr class="border border-light">
                                </div>
                            </div>
                            <div class="row justify-content-center mb-3">
                                <div class="col-6 col-md-4 col-lg-4" v-for="participante in participantes"
                                    :key="participante.id" v-reveal="'bottom'">
                                    <div class="p-3">
                                        <img :src="participante.foto" class="w-100 rounded-4" :alt="participante.nome">
                                        <p class="text-center fs-5">
                                            <b>{{ participante.nome }}</b>
                                        </p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- programacao -->
            <section id="programacao" style="background-color: #eeeeee;">
                <div class="container py-3 py-lg-5 text-azulescuro">
                    <div class="row">
                        <h2 class="fw-bold text-center" v-reveal="'bottom'">
                            PROGRAMAÇÃO
                        </h2>
                    </div>
                    <div class="row">
                        <div class="col">
                            <img src="@/assets/img/programacao.png" alt="Programação do curso" class="w-100"
                                v-reveal="'bottom'">
                        </div>
                    </div>
                </div>
            </section>

            <!-- cadastro -->
            <section class="bg-cadastro">
                <div class="container py-3 py-lg-5 text-light">
                    <div class="row">
                        <div class="col-12">
                            <h2 class="fw-bold text-center mb-3" v-reveal="'bottom'">
                                INSCREVA-SE
                            </h2>
                            <p class="text-center fs-5" v-reveal="'bottom'">
                                O curso Gestão da Carreira do Endoscopista: Finanças, Temas Legais e
                                Inovação/Produtividade está com inscrições abertas! Uma oportunidade única
                                para profissionalizar sua carreira com foco em finanças, segurança jurídica e inovação.
                            </p>
                            <p class="text-center fs-5" v-reveal="'bottom'">
                                Aproveite para aprender com especialistas e se preparar para os desafios do dia a dia.
                                As vagas são limitadas — não fique de fora! Inscreva-se agora e dê um passo à frente na
                                sua trajetória.
                            </p>
                            <p class="text-center mb-0" v-reveal="'bottom'">
                                <RouterLink to="/cadastro" class="px-4 fs-5 btn btn-azulescuro btn-lg">
                                    Fazer a minha inscrição!
                                </RouterLink>
                            </p>
                        </div>
                    </div>
                </div>
            </section>

            <!-- apoio -->
            <ApoioComponent id="apoio" />
        </main>
    </Layout>
</template>

<style lang="css" scoped>
.bg-participantes {
    background-image: url('@/assets/img/participantes_section.png');
    background-position: center top;
    background-repeat: no-repeat;
    background-size: cover
}

.bg-cadastro {
    background-image: url('@/assets/img/cadastro_section.png');
    background-position: center top;
    background-repeat: no-repeat;
    background-size: cover
}
</style>