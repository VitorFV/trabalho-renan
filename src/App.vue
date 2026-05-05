<script setup lang="ts">
import { onMounted, ref } from "vue";
import type Produto from "./models/produto";
import http from "./http";

const produtos = ref([] as Produto[]);

const produto = ref({} as Produto);

onMounted(listarProduto);

async function listarProduto() {
  const response = await http.get("/produtos");
  produtos.value = response.data;
}

async function cadastrarPost() {
  const response = await http.post("/produtos", produto.value);
  if (response.status < 300) {
    produto.value = {} as Produto;
    alert("Produto cadastrado com sucesso");
    listarProduto();
  } else alert("Produto não cadastrado");
}
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <form @submit.prevent="cadastrarPost">
          <div class="mb-3">
            <label class="form-label">Id</label>
            <input class="form-control" type="number" v-model="produto.id" />
          </div>
          <div class="mb-3">
            <label class="form-label">Nome</label>
            <input class="form-control" type="text" v-model="produto.nome" />
          </div>
          <div class="mb-3">
            <label class="form-label">Preço</label>
            <input class="form-control" type="number" v-model="produto.preco" />
          </div>
          <div class="mb-3">
            <label class="form-label">Estoque</label>
            <input
              class="form-control"
              type="number"
              v-model="produto.estoque"
            />
          </div>
          <button class="btn btn-primary" type="submit">Salvar</button>
        </form>
      </div>
    </div>
    <table class="table">
      <thead>
        <tr>
          <th>Id</th>
          <th>Nome</th>
          <th>Preço</th>
          <th>Estoque</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="p in produtos" :key="p.id">
          <td>{{ p.id }}</td>
          <td>{{ p.nome }}</td>
          <td>{{ p.preco }}</td>
          <td>{{ p.estoque }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped></style>
