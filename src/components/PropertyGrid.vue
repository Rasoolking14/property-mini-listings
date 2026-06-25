<template>
  <section aria-label="Property listings">
    <div class="grid__head">
      <p class="grid__count">
        Showing <strong>{{ properties.length }}</strong>
        {{ properties.length === 1 ? 'stay' : 'stays' }}
      </p>
    </div>

    <!-- Empty state: direction, not just a shrug -->
    <div v-if="properties.length === 0" class="empty">
      <span class="empty__mark" aria-hidden="true">⌖</span>
      <h3 class="empty__title">No stays match your search</h3>
      <p class="empty__text">
        Try a different suburb, clear the search, or raise the price ceiling.
      </p>
    </div>

    <!-- Animated grid (stretch: card transitions on filter/sort) -->
    <TransitionGroup v-else name="card" tag="div" class="grid">
      <PropertyCard
        v-for="property in properties"
        :key="property.id"
        :property="property"
        :is-favourite="favourites.includes(property.id)"
        @toggle-favourite="$emit('toggle-favourite', $event)"
      />
    </TransitionGroup>
  </section>
</template>

<script>
import PropertyCard from './PropertyCard.vue'

export default {
  name: 'PropertyGrid',
  components: { PropertyCard },
  props: {
    properties: { type: Array, required: true },
    favourites: { type: Array, default: () => [] }
  },
  emits: ['toggle-favourite']
}
</script>

<style scoped>
.grid__head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 26px 0 16px;
}

.grid__count {
  margin: 0;
  font-size: 0.92rem;
  color: var(--muted);
}

.grid__count strong {
  color: var(--ink);
  font-family: var(--font-display);
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 22px;
}

/* --- Transitions --- */
.card-enter-active {
  transition: opacity 0.35s ease, transform 0.35s ease;
}
.card-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
  position: absolute;
}
.card-enter-from {
  opacity: 0;
  transform: translateY(14px) scale(0.98);
}
.card-leave-to {
  opacity: 0;
  transform: scale(0.96);
}
.card-move {
  transition: transform 0.4s ease;
}

/* --- Empty state --- */
.empty {
  text-align: center;
  padding: 64px 24px;
  background: var(--surface-warm);
  border: 1px dashed var(--line);
  border-radius: var(--r-lg);
}

.empty__mark {
  font-size: 2.4rem;
  color: var(--sea);
  display: block;
  margin-bottom: 8px;
}

.empty__title {
  font-size: 1.3rem;
  margin-bottom: 6px;
}

.empty__text {
  margin: 0;
  color: var(--muted);
}
</style>
