<script setup>
  const props = defineProps({
    produto: {
      type: Object,
      required: true,
    }
  })
</script>

<template>
  <div class="p-6 bg-white flex flex-col gap-2 rounded-xl border-2 border-gray-300 animate-card-entrada">
    <img src="../assets/images/pizza.png" :alt="produto.descricao"
      class="w-8"
    >
    <h3 class="text-2xl font-semibold text-gray-500">{{produto.nome}}</h3>
    <span class="px-3 text-xs font-semibold text-orange-900 py-1 bg-orange-100 rounded-sm border-1 border-orange-300 w-fit">{{ produto.categoria }}</span>
    <p class="text-sm text-gray-500">{{produto.descricao}}</p>
    <span class="font-semibold text-green-600">R$ {{produto.preco}}</span>
  </div>
</template>