<template>
    <div class="box">
        <div class="columns"> <!-- columns no plural -->
            <div 
                class="column is-8" 
                role="form" 
                aria-label="Formulário para criação de uma nova tarefa"
            ><!-- column no singular -->
                <input 
                    type="text" 
                    class="input" 
                    placeholder="Qual tarefa você deseja iniciar?"
                />
            </div><!-- column no singular -->
            <div class="column">
                <div 
                    class="is-flex is-align-items-center is-justify-content-space-between"
                >
                    <section>
                        <strong>
                            {{ tempoDecorrido }}
                        </strong>
                    </section>
                    <button class="button" @click="iniciar">
                        <span class="icon">
                            <i class="fas fa-play"></i>
                        </span>
                        <span>play</span>
                    </button>
                    <button class="button" @click="finalizar">
                        <span class="icon">
                            <i class="fas fa-stop"></i>
                        </span>
                        <span>stop</span>
                    </button>
                </div>
            </div>
        </div>
    </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
export default defineComponent({
    name: 'MeuFormulário',
    data () {
        return {
            tempoEmSegundos: 0,
            cronometro: 0
        }
    },
    computed: {
        tempoDecorrido () : string {
            return new Date(this.tempoEmSegundos * 1000).toISOString().slice(11,19) //toISOString mostra data e hora atual em um formato pré-determinado e substr(11,8) limita para mostrar só o tempo (mas usei slice()11,19) pq substr foi depreciado pelo js. E this.tempoEmSegundos * 1000 define que a contagem começa do zero, senão mostraria tempo atual
        }
    },
    methods: {
        iniciar () {
            //começar o cronômetro. setInterval (ñ é do vue, é js) é em milissegungos, então 1 seg = 1000ms
            //A cada 1000ms executa esse código
            this.cronometro = setInterval(() => {
                this.tempoEmSegundos += 1
            }, 1000)
        },
        finalizar () {
            clearInterval(this.cronometro)
        }
    }
});
</script>