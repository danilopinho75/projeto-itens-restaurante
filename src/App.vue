<script setup>
  import { ref } from 'vue';
import ProductCard from './components/ProductCard.vue';

  const produtos = ref([]);

  const produtoNovo = ref({
    nome: '',
    descricao: '',
    preco: 0,
    categoria: ''
  });

  function adicionarProduto() {
    produtos.value.push({
      id: produtos.value.length + 1,
      ...produtoNovo.value,
    });

    produtoNovo.value = {
      nome: '',
      descricao: '',
      preco: 0,
      categoria: ''
    }
  }
</script>

<template>
  <main class="flex flex-col gap-10 px-16 py-10 min-h-screen bg-gray-100 font-sans">
    <h1 class="text-5xl font-semibold text-orange-500">Cardápio do Restaurante</h1>

    <form @submit.prevent="adicionarProduto" class="grid grid-cols-4 gap-4 items-end">
      <div class="flex flex-col gap-2">
        <label class="text-sm text-gray-700 font-semibold" for="nome">Nome</label>
        <input v-model="produtoNovo.nome" class="p-5 bg-white rounded-xl text-sm text-gray-600 border-1 border-gray-200 focus:outline-gray-300" id="nome" type="text" placeholder="Nome do produto" required />
      </div>
      <div class="flex flex-col gap-2">
        <label class="text-sm text-gray-700 font-semibold" for="descricao">Descrição</label>
        <input v-model="produtoNovo.descricao" class="p-5 bg-white rounded-xl text-sm text-gray-600 border-1 border-gray-200 focus:outline-gray-300" type="text" id="descricao" placeholder="Descrição do pedido" required />
      </div>
      <div class="flex flex-col gap-2">
        <label class="text-sm text-gray-700 font-semibold" for="descricao">Categoria</label>
        <input v-model="produtoNovo.categoria" class="p-5 bg-white rounded-xl text-sm text-gray-600 border-1 border-gray-200 focus:outline-gray-300" type="text" id="descricao" placeholder="Categoria do pedido" required />
      </div>
      <div class="flex flex-col gap-2">
        <label class="text-sm text-gray-700 font-semibold" for="preco">Preço</label>
        <input v-model="produtoNovo.preco" class="p-5 bg-white rounded-xl text-sm text-gray-600 border-1 border-gray-200 focus:outline-gray-300" type="number" id="preco" placeholder="Preço do pedido" required />
      </div>

      <button class="bg-orange-400 cursor-pointer p-5 rounded-xl font-semibold text-orange-950 transition duration-500 ease-in-out hover:bg-orange-300 hover:translate-y-0.5 focus:outline-0" type="submit">Adicionar Produto</button>
    </form>

    <section class="w-full flex flex-col gap-5">
      <h2 class="text-2xl font-semibold text-orange-500">Lista de produtos</h2>
      <div class="w-full grid grid-cols-5 gap-5">
        <ProductCard v-for="produto in produtos" :key="produto.id" :produto="produto" />
      </div>
    </section>
  </main>
</template>

<style scoped>
</style>
