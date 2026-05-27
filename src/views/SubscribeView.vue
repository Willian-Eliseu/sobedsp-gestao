<script setup>
import Layout from '@/layouts/DefaultLayout.vue'
import { onMounted, ref } from 'vue'
import { useAlert } from '@/services/alertService'
import { useSiteStore } from '@/stores/website'
import { useRouter } from 'vue-router'
import api from '@/services/api'

const { showAlert } = useAlert()
const siteStore = useSiteStore()
const ipAdress = ref('')
const formularyData = ref({})
const router = useRouter()
const isSubmiting = ref(false)
const emailConfirmed = ref(true)
const controleCadastroPresencial = ref(true);
const quantidadePresencial = ref(0);

const estadosBrasileiros = [
    "AC", "AL", "AM", "AP", "BA", "CE", "DF", "ES", "GO",
    "MA", "MG", "MS", "MT", "PA", "PB", "PE", "PI", "PR",
    "RJ", "RN", "RO", "RR", "RS", "SC", "SE", "SP", "TO"
];

const getIpAdress = async () => {
    try {
        const response = await fetch('https://api.ipify.org?format=json');
        const data = await response.json();
        ipAdress.value = data.ip;
        formularyData.value.dataIp = ipAdress.value
    } catch (error) {
        console.error('Error fetching IP address:', error);
    }
}

const handleSubmit = async () => {
    if (formularyData.value.dataEmail != formularyData.value.confirm_email) {
        showAlert({
            title: 'Atenção',
            message: 'Os emails precisam ser iguais',
            type: 'warning'
        })
        return
    }

    isSubmiting.value = true
    const payload = formularyData.value
    payload.dataEvento = siteStore.eventId
    payload.dataPagina = 'Sobed-SP Gestão';
    payload.dataEnable = 1;

    try {
        const response = await api.post('/subscribe/', payload)
        const data = response.data

        if (data.estado != 1) {
            throw new Error(data.message)
        }

        let userData = data.dados
        siteStore.login({
            isEnabled: (userData.enabled == 1) ? true : false,
            firstname: userData.firstname,
            lastname: userData.lastname,
            email: userData.email,
            userId: userData.id,
        });

        showAlert({
            title: 'Sucesso',
            message: 'Sua inscrição foi realizada com sucesso! Você receberá um email de confirmação em breve!',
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
        isSubmiting.value = false
    }
}

const emailConfirmation = () => {
    if (formularyData.value.dataEmail != formularyData.value.confirm_email) {
        emailConfirmed.value = false
    } else {
        emailConfirmed.value = true
    }
}

const cpfFormat = (evt) => {
    const value = evt.target.value
    const cpfPattern = value
        .replace(/\D/g, '')
        .replace(/(\d{3})(\d)/, '$1.$2')
        .replace(/(\d{3})(\d)/, '$1.$2')
        .replace(/(\d{3})(\d)/, '$1-$2')
        .replace(/(-\d{2})\d+?$/, '$1')

    formularyData.dataCpf = cpfPattern
}

const getTotalPresentSubscribes = async () => {
    try {
        const response = await api.get(`/cadastro-por-categoria/?categoria=1166&event=${siteStore.eventId}`);
        const data = response.data;
        if (data.code != 1) {
            throw new Error('Não foi possível obter os dados');
        }

        quantidadePresencial.value = 100 - parseInt(data.quantidade);

        if (data.quantidade >= 100) {
            controleCadastroPresencial.value = false;
        }
    } catch (error) {
        console.log(error.message);
    }
}

onMounted(() => {
    getIpAdress()
    getTotalPresentSubscribes()
    formularyData.value = {
        dataContatoTbr: false,
        dataTreatment: '',
        dataCategory: '',
        dataCouncilState: '',
        dataTreatment: '',
    }
})
</script>

<template>
    <Layout>
        <main>
            <section class="bg-default" style="min-height: calc(100dvh - (67px + 56px));">
                <div class="container py-3 py-lg-5">
                    <!-- title -->
                    <div class="row">
                        <div class="col">
                            <h1 class="text-center mb-3 text-azulescuro fw-bold" v-reveal="'bottom'">CADASTRO</h1>
                            <p class="text-center mb-3 fs-5 fw-semibold" v-reveal="'bottom'">
                                Curso Gestão da Carreira do Endoscopista:
                                <br>
                                Finanças, Temas Legais e Inovação/Produtividade
                            </p>
                            <p class="text-center" v-reveal="'bottom'" v-if="controleCadastroPresencial">
                                Vagas presenciais disponíveis: {{ quantidadePresencial }}
                            </p>
                        </div>
                    </div>

                    <!-- form -->
                    <div class="row">
                        <div class="col-lg-9 mx-auto">
                            <form @submit.prevent="handleSubmit">
                                <div class="container">
                                    <div class="row">
                                        <div class="col">
                                            <p class="text-success fw-semibold text-center text-lg-start"
                                                v-reveal="'bottom'">
                                                Campos obrigatórios (*)
                                            </p>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="col-md-3 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <!-- categoria -->
                                                <label for="categoria" class="text-principal fw-semibold fs-5"><sup
                                                        class="text-success">*</sup> Categoria:</label>
                                                <select name="categoria" id="categoria"
                                                    v-model="formularyData.dataCategory"
                                                    class="form-select border-2 border-azulescuro fs-5" required>
                                                    <option value="">Selecione</option>
                                                    <option value="1165">Online</option>
                                                    <option v-if="controleCadastroPresencial" value="1166">Presencial
                                                    </option>
                                                </select>
                                            </div>
                                        </div>
                                        <div class="col-md-3 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <!-- tratamento -->
                                                <label for="tratamento" class="text-principal fw-semibold fs-5"><sup
                                                        class="text-success">*</sup> Tratamento:</label>
                                                <select name="tratamento" id="tratamento"
                                                    v-model="formularyData.dataTreatment"
                                                    class="form-select border-2 border-azulescuro fs-5" required>
                                                    <option value="">Selecione</option>
                                                    <option value="Dr.">Dr.</option>
                                                    <option value="Dra.">Dra.</option>
                                                    <option value="Prof.">Prof.</option>
                                                    <option value="Profa.">Profa.</option>
                                                    <option value="Sr.">Sr.</option>
                                                    <option value="Sra.">Sra.</option>
                                                </select>
                                            </div>
                                        </div>
                                        <div class="col-md-3 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <!-- celular -->
                                                <label for="celular" class="text-principal fw-semibold fs-5"><sup
                                                        class="text-success">*</sup> Celular:</label>
                                                <input type="text" id="celular" placeholder="(99) 99999-9999"
                                                    class="form-control border-2 border-azulescuro fs-5"
                                                    v-model="formularyData.dataCellphone" required>
                                            </div>
                                        </div>
                                        <div class="col-md-3 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <!-- cpf -->
                                                <label for="cpf" class="text-principal fw-semibold fs-5"><sup
                                                        class="text-success">*</sup> CPF:</label>
                                                <input type="text" id="cpf" placeholder="999.999.999-99"
                                                    class="form-control border-2 border-azulescuro fs-5"
                                                    v-model="formularyData.dataCpf" @input="cpfFormat" required>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="col-md-6 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <label for="subscribeName" class="text-principal fw-semibold fs-5"><sup
                                                        class="text-success">*</sup> Nome Completo:</label>
                                                <input type="text" id="subscribeName" v-model="formularyData.dataName"
                                                    class="form-control border-2 border-azulescuro fs-5"
                                                    placeholder="Insira seu nome" required>
                                            </div>
                                        </div>
                                        <div class="col-md-4 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <label for="crm" class="text-principal fw-semibold fs-5">CRM:</label>
                                                <input type="text" id="crm" v-model="formularyData.dataCouncilNumber"
                                                    class="form-control border-2 border-azulescuro fs-5">
                                            </div>
                                        </div>
                                        <div class="col-md-2 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <label for="crmUF"
                                                    class="text-principal fw-semibold fs-5">CRM-UF:</label>
                                                <select id="crmUF" class="form-select border-2 border-azulescuro fs-5"
                                                    v-model="formularyData.dataCouncilState">
                                                    <option value="">Selecione</option>
                                                    <option v-for="estado in estadosBrasileiros" :key="estado"
                                                        :value="estado">{{ estado }}</option>
                                                </select>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="col-md-6 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <!-- email -->
                                                <label for="email" class="text-principal fw-semibold fs-5"><sup
                                                        class="text-success">*</sup> Email:</label>
                                                <input type="email" id="email" v-model="formularyData.dataEmail"
                                                    class="form-control border-2 border-azulescuro fs-5"
                                                    placeholder="Insira seu email" required>
                                            </div>
                                        </div>
                                        <div class="col-md-6 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <!-- email confirmation -->
                                                <label for="email_confirmation"
                                                    class="text-principal fw-semibold fs-5"><sup
                                                        class="text-success">*</sup> Confirme seu email:</label>
                                                <input type="email" id="email_confirmation"
                                                    v-model="formularyData.confirm_email"
                                                    :class="['form-control border-2 fs-5', emailConfirmed ? 'border-azulescuro' : 'border-danger']"
                                                    placeholder="Confirme seu email" @input="emailConfirmation"
                                                    required>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="col-md-6 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <!-- profissão -->
                                                <label for="profissao" class="text-principal fw-semibold fs-5"><sup
                                                        class="text-success">*</sup> Profissão:</label>
                                                <input type="text" id="profissao" v-model="formularyData.dataOccupation"
                                                    class="form-control border-2 border-azulescuro fs-5" required>
                                            </div>
                                        </div>
                                        <div class="col-md-6 mb-3" v-reveal="'bottom'">
                                            <div class="form-group">
                                                <!-- instituição -->
                                                <label for="instituicao" class="text-principal fw-semibold fs-5"><sup
                                                        class="text-success">*</sup> Instituição:</label>
                                                <input type="text" id="instituicao"
                                                    v-model="formularyData.dataInstitution"
                                                    class="form-control border-2 border-azulescuro fs-5" required>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="col" v-reveal="'bottom'">
                                            <div class="form-check">
                                                <input class="form-check-input border-2 border-azulescuro rounded fs-5"
                                                    type="checkbox" id="contactConsent"
                                                    v-model="formularyData.dataContatoTbr">
                                                <label class="form-check-label fs-5 text-principal"
                                                    for="contactConsent">
                                                    Aceito receber informações de eventos conforme apresentado na <a
                                                        href="https://privacidade.tbr.com.br/" target="_blank"
                                                        class="fw-semibold text-decoration-none text-success">política
                                                        de privacidade da TBR</a>.
                                                </label>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="col">
                                            <p class="fs-5 mb-2 text-principal" v-reveal="'bottom'">
                                                Ao se cadastrar você confirma a veracidade dos dados informados.
                                            </p>
                                            <p class="fs-5 text-principal" v-reveal="'bottom'">
                                                Um email de confirmação será enviado após a realização da sua inscrição.
                                            </p>
                                        </div>
                                    </div>
                                    <div class="row">
                                        <div class="col-auto mx-auto d-grid" v-reveal="'bottom'">
                                            <button type="submit" class="btn btn-azulescuro fs-5 rounded-4 px-5"
                                                :disabled="isSubmiting">
                                                <font-awesome-icon icon="fa-solid fa-spinner" spin v-if="isSubmiting" />
                                                {{ isSubmiting ? 'Enviando... aguarde' : 'Fazer a minha inscrição' }}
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