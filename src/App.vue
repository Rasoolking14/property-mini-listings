<template>
  <div class="app">
    <SiteHeader :total="properties.length" :available="availableCount" />

    <main class="shell main">
      <ListingControls
        v-model:search="searchQuery"
        v-model:sort="sortOrder"
        v-model:max-price="maxPrice"
        :price-floor="priceFloor"
        :price-ceiling="priceCeiling"
      />

      <PropertyGrid
        :properties="visibleProperties"
        :favourites="favourites"
        @toggle-favourite="toggleFavourite"
      />
    </main>

    <footer class="footer">
      <div class="shell">
        <p>
          Homes &amp; Beyond · Cape Town ·
          <span v-if="favourites.length">
            {{ favourites.length }} saved
            {{ favourites.length === 1 ? 'favourite' : 'favourites' }}
          </span>
          <span v-else>Tap the heart to save a stay</span>
        </p>
      </div>
    </footer>
  </div>
</template>

<script>
import SiteHeader from './components/SiteHeader.vue'
import ListingControls from './components/ListingControls.vue'
import PropertyGrid from './components/PropertyGrid.vue'
import { properties } from './data/properties.js'

const STORAGE_KEY = 'hb-favourites'

export default {
  name: 'App',
  components: { SiteHeader, ListingControls, PropertyGrid },
  data() {
    return {
      properties,
      searchQuery: '',
      sortOrder: 'none', // 'none' | 'asc' | 'desc'
      maxPrice: this.ceilingPrice(),
      favourites: this.loadFavourites()
    }
  },
  computed: {
    priceFloor() {
      return Math.min(...this.properties.map((p) => p.price))
    },
    priceCeiling() {
      return Math.max(...this.properties.map((p) => p.price))
    },
    availableCount() {
      return this.properties.filter((p) => p.available).length
    },
    // Search filter + price filter + sort — all derived, no mutation
    visibleProperties() {
      const term = this.searchQuery.trim().toLowerCase()

      let list = this.properties.filter((p) => {
        const matchesTerm =
          !term ||
          p.title.toLowerCase().includes(term) ||
          p.location.toLowerCase().includes(term)
        const withinBudget = p.price <= this.maxPrice
        return matchesTerm && withinBudget
      })

      if (this.sortOrder === 'asc') {
        list = [...list].sort((a, b) => a.price - b.price)
      } else if (this.sortOrder === 'desc') {
        list = [...list].sort((a, b) => b.price - a.price)
      }

      return list
    }
  },
  methods: {
    ceilingPrice() {
      return Math.max(...properties.map((p) => p.price))
    },
    loadFavourites() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY)
        return raw ? JSON.parse(raw) : []
      } catch (e) {
        return []
      }
    },
    toggleFavourite(id) {
      if (this.favourites.includes(id)) {
        this.favourites = this.favourites.filter((fav) => fav !== id)
      } else {
        this.favourites = [...this.favourites, id]
      }
    }
  },
  watch: {
    // Stretch: persist favourites across sessions
    favourites: {
      handler(value) {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
        } catch (e) {
          /* storage unavailable — fail quietly */
        }
      },
      deep: true
    }
  }
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main {
  flex: 1;
  width: 100%;
  padding-top: 28px;
  padding-bottom: 48px;
}

.footer {
  background: var(--ink);
  color: #cfe0dc;
  padding: 22px 0;
  font-size: 0.88rem;
}

.footer p {
  margin: 0;
}
</style>
