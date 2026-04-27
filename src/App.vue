<script setup lang="ts">
import { ref } from 'vue'


export interface Tarefa {
  id: number
  texto: string
  concluida: boolean
}

const novaTarefaTexto = ref('')
const listatarefas = ref<Tarefa[]>([])
let contador = 1

function salvaTarefa() {
  if (!novaTarefaTexto.value.trim()) return

  listatarefas.value.push({
    id: contador++,
    texto: novaTarefaTexto.value,
    concluida: false 
  })

  novaTarefaTexto.value = '' 
}

function alternarStatus(id: number) {
  const tarefa = listatarefas.value.find(t => t.id === id)
  if (tarefa) {
    tarefa.concluida = !tarefa.concluida
  }
}
</script>

<template>
  <div class="container">
    <div class="row mb-4">
      <div class="col">
        <div class="input-group">
          <input 
            v-model="novaTarefaTexto" 
            type="text" 
            class="form-control" 
            placeholder="Digite uma nova tarefa..."
            @keyup.enter="salvaTarefa"
          />
           <button class="btn btn-success" @click="salvaTarefa">Adicionar</button>
        </div>
      </div>
    </div>

    <table class="table table-hover border">
      <thead class="table-dark">
        <tr>
          <th style="width: 50px">#</th>
          <th>Tarefa</th>
          <th>Status</th>
          <th>Ação</th>
        </tr>
      </thead>
        <tr v-for="item in listatarefas" :key="item.id">
          <td>{{ item.id }}</td>
          <td>{{ item.texto }}</td>
          <td>
            <span v-if="!item.concluida" class="badge bg-warning text-dark">Pendente</span>
            <span v-else class="badge bg-success">Concluída</span>
          </td>
          <td>
            <button 
              @click="alternarStatus(item.id)"
              :class="item.concluida ? 'btn btn-outline-secondary btn-sm' : 'btn btn-outline-success btn-sm'">
              {{ item.concluida ? 'Desfazer' : 'Concluir' }}
            </button>
          </td>
        </tr>
    </table>
  </div>
</template>

<style>

.button {
  border-radius: 50%; /* não ta funcionando aaaaaaaaaaaaaaa */
}
</style>