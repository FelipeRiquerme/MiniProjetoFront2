<script setup lang="ts">
import { ref } from 'vue'
import type Funcionario from './models/Funcionario'

const funcionario = ref<Funcionario>({
  nome: '',
  email: '',
  cargo: '',
  salario: 0
})

const lista = ref<Funcionario[]>([])
const ordenacao = ref('nome')
const editando = ref(false)
const indexEditando = ref<number | null>(null)
const erro = ref('')


function validar(): boolean {
  if (!funcionario.value.nome) {
    erro.value = 'Nome não pode ser vazio'
    return false
  }

  if (!funcionario.value.cargo) {
    erro.value = 'Cargo não pode ser vazio'
    return false
  }

  if (!funcionario.value.email.includes('@')) {
    erro.value = 'Email inválido'
    return false
  }

  if (funcionario.value.salario <= 0) {
    erro.value = 'Salário deve ser maior que zero'
    return false
  }

  const emailExiste = lista.value.some((f, i) =>
    f.email === funcionario.value.email && i !== indexEditando.value
  )

  if (emailExiste) {
    erro.value = 'Já existe um funcionário com esse email'
    return false
  }

  erro.value = ''
  return true
}

function salvaFuncionario() {
  if (!validar()) return

  if (editando.value && indexEditando.value !== null) {
    lista.value[indexEditando.value] = { ...funcionario.value }
    editando.value = false
    indexEditando.value = null
  } else {
    lista.value.push({ ...funcionario.value })
  }

  funcionario.value = {
    nome: '',
    email: '',
    cargo: '',
    salario: 0
  }

  ordenaLista()
}


function editarFuncionario(index: number) {
  const item = lista.value[index]
  if (!item) return

  funcionario.value = { ...item }
  editando.value = true
  indexEditando.value = index
}


function excluirFuncionario(index: number) {
  lista.value.splice(index, 1)
}


function ordenaLista() {
  if (ordenacao.value === 'nome') {
    lista.value.sort((a, b) => a.nome.localeCompare(b.nome))
  } else if (ordenacao.value === 'cargo') {
    lista.value.sort((a, b) => a.cargo.localeCompare(b.cargo))
  } else if (ordenacao.value === 'salario') {
    lista.value.sort((a, b) => a.salario - b.salario)
  }
}


function formatarSalario(valor: number) {
  return valor.toLocaleString('pt-BR', {
    style: 'currency',
    currency: 'BRL'
  })
}
</script>

<template>


  <nav class="navbar navbar-expand-lg bg-body-tertiary w-100">
    <div class="container-fluid">
      <a class="navbar-brand fw-bold">SENAi</a>

      <div class="d-flex">
        <a class="nav-link me-3">Home</a>
        <a class="nav-link">Sobre</a>
      </div>
    </div>
  </nav>


  <div class="container-fluid mt-4 px-4">
    <div class="row justify-content-center">
      <div class="col-12">

        <div v-if="erro" class="alert alert-danger">
          {{ erro }}
        </div>

        <!-- FORMULÁRIO -->
        <form @submit.prevent="salvaFuncionario">

          <div class="mb-3">
            <label class="form-label">Nome</label>
            <input v-model="funcionario.nome" type="text" class="form-control">
          </div>

          <div class="mb-3">
            <label class="form-label">Email</label>
            <input v-model="funcionario.email" type="text" class="form-control">
          </div>

          <div class="mb-3">
            <label class="form-label">Cargo</label>
            <input v-model="funcionario.cargo" type="text" class="form-control">
          </div>

          <div class="mb-3">
            <label class="form-label">Salário</label>
            <input v-model.number="funcionario.salario" type="number" class="form-control">
          </div>

          <button type="submit" class="btn btn-primary">
            {{ editando ? 'Atualizar' : 'Salvar' }}
          </button>

        </form>

        <div class="mt-4">
          <label class="form-label">Ordenação</label>

          <select v-model="ordenacao" @change="ordenaLista" class="form-select">
            <option value="nome">Nome</option>
            <option value="cargo">Cargo</option>
            <option value="salario">Salário</option>
          </select>
        </div>

        <table class="table table-striped mt-4">
          <thead>
            <tr>
              <th>Nome</th>
              <th>Email</th>
              <th>Cargo</th>
              <th>Salário</th>
              <th>Ações</th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="(item, index) in lista" :key="item.email">
              <td>{{ item.nome }}</td>
              <td>{{ item.email }}</td>
              <td>{{ item.cargo }}</td>
              <td>{{ formatarSalario(item.salario) }}</td>
              <td>
                <button 
                  class="btn btn-danger btn-sm me-2"
                  @click="excluirFuncionario(index)"
                >
                  🗑
                </button>

                <button 
                  class="btn btn-warning btn-sm"
                  @click="editarFuncionario(index)"
                >
                  ✏️
                </button>
              </td>
            </tr>
          </tbody>
        </table>

      </div>
    </div>
  </div>
</template>

<style>
body {
  background-color: #61a2d8;
}
</style>