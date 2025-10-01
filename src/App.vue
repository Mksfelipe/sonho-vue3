<template>
  <div class="font-sans text-gray-800">
    <!-- Hero Section -->
    <section class="bg-green-600 text-white py-24 text-center">
      <h1 class="text-4xl font-bold">Imobiliária Sonho</h1>
      <p class="text-lg mt-4">Realizando o sonho da casa própria com confiança e agilidade.</p>
      <a href="https://wa.me/5585991348978" target="_blank"
         class="mt-6 inline-block bg-white text-green-600 px-6 py-3 rounded-lg font-semibold">
        Fale Conosco no WhatsApp
      </a>
    </section>

    <!-- Imóveis em Destaque -->
    <section class="py-16 px-6 max-w-6xl mx-auto">
      <h2 class="text-2xl font-bold text-center mb-8">Imóveis em Destaque</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div v-for="imovel in imoveis" :key="imovel.id" class="border rounded-lg shadow">
          <img :src="imovel.image" class="w-full h-48 object-cover rounded-t-lg" />
          <div class="p-4">
            <h3 class="font-semibold text-lg">{{ imovel.title }}</h3>
            <p class="text-sm text-gray-600">{{ imovel.description }}</p>
            <p class="font-bold text-green-600 mt-2">R$ {{ imovel.price.toLocaleString() }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white text-center py-6">
      © 2025 Imobiliária Sonho - Todos os direitos reservados.
    </footer>
  </div>
</template>

<script setup>
const imoveis = [
  { id: 1, title: "Casa Aconchegante no Campo", description: "4 suítes · 4 vagas · 250 m²", price: 1790000, image: "/images/casa1.jpg" },
  { id: 2, title: "Apartamento Moderno", description: "3 quartos · 2 vagas · 120 m²", price: 950000, image: "/images/casa2.jpg" },
  { id: 3, title: "Cobertura Luxuosa", description: "5 suítes · Piscina · Vista Mar", price: 3200000, image: "/images/casa3.jpg" },
]
</script>
