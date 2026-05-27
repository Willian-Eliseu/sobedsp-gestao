<script setup>
import { useSiteStore } from '@/stores/website';
import { RouterLink, useRouter } from 'vue-router';
import { onMounted, ref } from 'vue';

const siteStore = useSiteStore();
const router = useRouter();
const fixedNavbar = ref(false);

const logOut = () => {
    siteStore.logout()
    localStorage.removeItem('tokenJwt')
    router.push('/')
}

const onScroll = () => {
    window.addEventListener('scroll', () => {
        if (window.scrollY > 100) {
            fixedNavbar.value = true
        } else {
            fixedNavbar.value = false
        }
    })
}

onMounted(() => {
    onScroll()
})
</script>

<template>
    <header>
        <nav :class="['navbar navbar-expand-xl bg-light shadow', { 'fixed-top': fixedNavbar }]" data-bs-theme="light">
            <div class="container">
                <a class="navbar-brand" href="/">
                    <!-- logo -->
                    <img src="@/assets/img/logo.png" alt="Logo" height="40" class="d-inline-block align-text-top">
                </a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav"
                    aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="collapse navbar-collapse justify-content-end" id="navbarNav">
                    <ul class="navbar-nav fw-bold">
                        <li class="nav-item ms-lg-2">
                            <RouterLink class="nav-link" to="/">HOME</RouterLink>
                        </li>
                        <li class="nav-item ms-lg-2">
                            <RouterLink class="nav-link" to="/#sobre">SOBRE</RouterLink>
                        </li>
                        <li class="nav-item ms-lg-2">
                            <RouterLink class="nav-link" to="/#participantes">PARTICIPANTES</RouterLink>
                        </li>
                        <li class="nav-item ms-lg-2">
                            <RouterLink class="nav-link" to="/#programacao">PROGRAMAÇÃO</RouterLink>
                        </li>
                        <li class="nav-item ms-lg-2">
                            <RouterLink class="nav-link" to="/#apoio">APOIO</RouterLink>
                        </li>
                        <li class="nav-item ms-lg-2">
                            <RouterLink class="nav-link" to="/suporte">SUPORTE</RouterLink>
                        </li>
                        <li class="nav-item ms-lg-2" v-if="!siteStore.isAuthenticated">
                            <RouterLink class="btn btn-outline-principal px-4 fw-bold" to="/cadastro">
                                INSCREVA-SE
                            </RouterLink>
                        </li>
                        <li class="nav-item ms-lg-2" v-if="siteStore.isAuthenticated">
                            <RouterLink class="nav-link" to="/conteudo">CONTEÚDO</RouterLink>
                        </li>
                        <li class="nav-item ms-lg-3 d-grid" v-else>
                            <RouterLink class="btn btn-principal px-4 fw-bold" to="/login">
                                Login
                            </RouterLink>
                        </li>
                        <li class="nav-item ms-lg-3 d-grid" v-if="siteStore.isAuthenticated">
                            <button class="btn btn-secondary px-4 fw-bold" @click="logOut">
                                Logout
                            </button>
                        </li>
                    </ul>
                </div>
            </div>
        </nav>
    </header>
</template>

<style lang="css" scoped></style>