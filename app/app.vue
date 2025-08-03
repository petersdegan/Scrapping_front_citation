
<script setup lang="ts">
import { ref } from 'vue'
import axios from 'axios'

const topic = ref('motivational')
const isScraping = ref(false)
const progress = ref({ current: 0, total: 0 })
const quotes = ref<any[]>([])
const downloadFormat = ref('json')

const scrapeQuotes = async () => {
  try {
    isScraping.value = true
    quotes.value = []
    
    const response = await axios.post('http://localhost:8000/scrape', {
      topic: topic.value,
      format: downloadFormat.value
    })
    
    quotes.value = response.data.data
  } catch (error) {
    console.error('Scraping failed:', error)
  } finally {
    isScraping.value = false
  }
}

const downloadData = () => {
  if (!quotes.value.length) return
  
  let content, mimeType, extension
  if (downloadFormat.value === 'json') {
    content = JSON.stringify(quotes.value, null, 2)
    mimeType = 'application/json'
    extension = 'json'
  } else {
    content = quotes.value.map(q => `${q.author},"${q.quote}",${q.link}`).join('\n')
    content = 'author,quote,link\n' + content
    mimeType = 'text/csv'
    extension = 'csv'
  }
  
  const blob = new Blob([content], { type: mimeType })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `quotes_${topic.value}.${extension}`
  a.click()
  URL.revokeObjectURL(url)
}
</script>

<template>
  <div class="container mx-auto p-4">
    <h1 class="text-2xl font-bold mb-4">Scrapping de Citations</h1>
    
    <div class="bg-white p-6 rounded-lg shadow-md">
      <div class="mb-4">
        <label for="topic" class="block text-sm font-medium text-gray-700">Topic</label>
        <input 
          v-model="topic" 
          id="topic" 
          type="text" 
          class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-500 focus:ring-indigo-500 p-2 border"
          placeholder="e.g. motivational"
        >
      </div>
      
      <div class="mb-4">
        <label class="block text-sm font-medium text-gray-700">Telecharger le format </label>
        <div class="mt-1 flex gap-4">
          <label class="inline-flex items-center">
            <input v-model="downloadFormat" type="radio" value="json" class="rounded border-gray-300 text-indigo-600 shadow-sm focus:border-indigo-500 focus:ring-indigo-500">
            <span class="ml-2">JSON</span>
          </label>
          <label class="inline-flex items-center">
            <input v-model="downloadFormat" type="radio" value="csv" class="rounded border-gray-300 text-indigo-600 shadow-sm focus:border-indigo-500 focus:ring-indigo-500">
            <span class="ml-2">CSV</span>
          </label>
        </div>
      </div>
      
      <div class="flex gap-2">
        <button 
          @click="scrapeQuotes" 
          :disabled="isScraping"
          class="inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md shadow-sm text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 disabled:bg-indigo-300"
        >
          {{ isScraping ? 'Scraping...' : 'Start Scraping' }}
        </button>
        
        <button 
          @click="downloadData" 
          :disabled="!quotes.length"
          class="inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md shadow-sm text-white bg-green-600 hover:bg-green-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-green-500 disabled:bg-green-300"
        >
          Telecharger 
        </button>
      </div>
      
      <div v-if="isScraping" class="mt-4">
        <div class="text-sm text-gray-600">Progress: {{ progress.current }} / {{ progress.total }}</div>
        <div class="w-full bg-gray-200 rounded-full h-2.5 mt-2">
          <div 
            class="bg-indigo-600 h-2.5 rounded-full" 
            :style="{ width: `${(progress.current / progress.total) * 100}%` }"
          ></div>
        </div>
      </div>
    </div>
    
    <div v-if="quotes.length" class="mt-6">
      <h2 class="text-xl font-semibold mb-3">Resultats  ({{ quotes.length }} quotes)</h2>
      <div class="space-y-4">
        <div v-for="(quote, index) in quotes" :key="index" class="bg-white p-4 rounded-lg shadow">
          <p class="text-lg italic">"{{ quote.quote }}"</p>
          <p class="text-right font-medium mt-2">— {{ quote.author }}</p>
          <a :href="quote.link" target="_blank" class="text-sm text-indigo-600 hover:underline">Voir sur ScrappingNotes</a>
        </div>
      </div>
    </div>
  </div>
</template>