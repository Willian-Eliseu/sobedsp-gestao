<script setup>
import Layout from '@/layouts/DefaultLayout.vue'
import { reactive, ref } from 'vue'
import api from '@/services/api'
import { useRouter, RouterLink } from 'vue-router';
import { useAlert } from '@/services/alertService'
import { useSiteStore } from '@/stores/website';

const { showAlert } = useAlert()
const siteStore = useSiteStore()
const router = useRouter()
const isSendingLoginRequest = ref(false)

const formLogin = reactive({
    email: '',
})

const handleLogin = async () => {
    isSendingLoginRequest.value = true

    try {
        const response = await api.get(`/login/?evento=${siteStore.eventId}&email=${formLogin.email}`)
        const data = response.data

        if (data.estado != 1) {
            throw new Error('Não foi possível verificar seu email. Por favor entre em contato com o suporte.')
        }

        let userData = data.dados
        siteStore.login({
            isAuthenticated: 'true',
            isEnabled: (userData.enabled == 1) ? true : false,
            firstname: userData.firstname,
            lastname: userData.lastname,
            email: userData.email,
            userId: userData.id
        })

        showAlert({
            title: 'Sucesso',
            message: data.message,
            type: 'success'
        })

        router.push({
            name: 'conteudo'
        })

    } catch (error) {
        showAlert({
            title: 'Error',
            message: error.message,
            type: 'error'
        })
    } finally {
        isSendingLoginRequest.value = false
    }
}

</script>

<template>
    <Layout>
        <main>
            <section class="bg-default" style="min-height: calc(100dvh - (67px + 56px));">
                <div class="container py-3 py-lg-5">
                    <!-- title -->
                    <div class="row">
                        <div class="col">
                            <h1 class="text-center mb-3 text-azulescuro fw-bold" v-reveal="'bottom'">LOGIN</h1>
                            <p class="text-center mb-3 fs-5 fw-semibold" v-reveal="'bottom'">
                                Curso Gestão da Carreira do Endoscopista:
                                <br>
                                Finanças, Temas Legais e Inovação/Produtividade
                            </p>
                        </div>
                    </div>
                    <!-- form -->
                    <div class="row">
                        <div class="col-lg-6 mx-auto pt-3">
                            <p class="text-center mb-0" v-reveal="'bottom'">
                                Coloque o seu email cadastrado para acessar o conteúdo.
                            </p>
                            <p class="text-center" v-reveal="'bottom'">
                                Ainda não se cadastrou? Faça seu cadastro clicando <RouterLink
                                    class="text-success fw-semibold text-decoration-none" to="/cadastro">aqui
                                </RouterLink>.
                            </p>
                            <form @submit.prevent="handleLogin">
                                <div class="container">
                                    <div class="row mb-3">
                                        <div class="col">
                                            <div class="form-group" v-reveal="'bottom'">
                                                <label for="email" class="text-principal mb-1">Email:</label>
                                                <input type="email" id="email" v-model="formLogin.email"
                                                    class="form-control border-2 border-azulescuro fs-5"
                                                    placeholder="Insira seu email" required>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="row mb-3">
                                        <div class="col">
                                            <p class="text-center" v-reveal="'bottom'">
                                                Precisa de ajuda? Clique <RouterLink to="/suporte"
                                                    class="text-required fw-semibold text-decoration-none text-success">
                                                    aqui</RouterLink> para entrar em contato com o suporte.
                                            </p>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="col-auto mx-auto d-grid" v-reveal="'bottom'">
                                            <button type="submit" class="px-5 fs-5 btn btn-azulescuro btn-lg rounded-4"
                                                :disabled="isSendingLoginRequest">
                                                <font-awesome-icon icon="fa-solid fa-spinner" spin
                                                    v-if="isSendingLoginRequest" />
                                                {{ isSendingLoginRequest ? 'Verificando... por favor aquarde' :
                                                    'Acessar' }}
                                            </button>
                                        </div>
                                    </div>
                                </div>
                            </form>
                        </div>
                    </div>
                </div>
            </section>
        </main>
    </Layout>
</template>

<style lang="css" scoped></style>