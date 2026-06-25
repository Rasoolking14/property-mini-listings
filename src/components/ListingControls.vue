<template>
  <section class="controls" aria-label="Search and filter listings">
    <div class="controls__row">
      <!-- Search: bound with v-model up to the parent -->
      <label class="field field--search">
        <span class="field__icon" aria-hidden="true">
          <svg viewBox="0 0 20 20" fill="none">
            <circle cx="9" cy="9" r="6" stroke="currentColor" stroke-width="2" />
            <path d="M14 14l4 4" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
          </svg>
        </span>
        <input
          :value="search"
          type="search"
          class="field__input"
          placeholder="Search by name or suburb…"
          aria-label="Search listings by name or suburb"
          @input="$emit('update:search', $event.target.value)"
        />
        <button
          v-if="search"
          type="button"
          class="field__clear"
          aria-label="Clear search"
          @click="$emit('update:search', '')"
        >
          ×
        </button>
      </label>

      <!-- Sort toggle: cycles none → low-to-high → high-to-low -->
      <button
        type="button"
        class="sort"
        :class="{ 'sort--active': sort !== 'none' }"
        @click="cycleSort"
      >
        <span class="sort__label">{{ sortLabel }}</span>
        <span class="sort__arrow" aria-hidden="true">{{ sortArrow }}</span>
      </button>
    </div>

    <!-- Stretch goal: price ceiling slider -->
    <div class="slider">
      <div class="slider__head">
        <label :for="sliderId" class="slider__label">Max price per night</label>
        <span class="slider__value">{{ formatPrice(maxPrice) }}</span>
      </div>
      <input
        :id="sliderId"
        type="range"
        class="slider__input"
        :min="priceFloor"
        :max="priceCeiling"
        :step="50"
        :value="maxPrice"
        @input="$emit('update:maxPrice', Number($event.target.value))"
      />
      <div class="slider__bounds">
        <span>{{ formatPrice(priceFloor) }}</span>
        <span>{{ formatPrice(priceCeiling) }}</span>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ListingControls',
  props: {
    search: { type: String, default: '' },
    sort: { type: String, default: 'none' }, // 'none' | 'asc' | 'desc'
    maxPrice: { type: Number, required: true },
    priceFloor: { type: Number, required: true },
    priceCeiling: { type: Number, required: true }
  },
  emits: ['update:search', 'update:sort', 'update:maxPrice'],
  data() {
    return {
      sliderId: 'price-ceiling'
    }
  },
  computed: {
    sortLabel() {
      if (this.sort === 'asc') return 'Price: low to high'
      if (this.sort === 'desc') return 'Price: high to low'
      return 'Sort by price'
    },
    sortArrow() {
      if (this.sort === 'asc') return '↑'
      if (this.sort === 'desc') return '↓'
      return '↕'
    }
  },
  methods: {
    cycleSort() {
      const next =
        this.sort === 'none' ? 'asc' : this.sort === 'asc' ? 'desc' : 'none'
      this.$emit('update:sort', next)
    },
    formatPrice(value) {
      return 'R' + value.toLocaleString('en-ZA')
    }
  }
}
</script>

<style scoped>
.controls {
  display: flex;
  flex-direction: column;
  gap: 18px;
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--r-lg);
  padding: 22px;
  box-shadow: var(--shadow-card);
}

.controls__row {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

/* --- Search field --- */
.field {
  position: relative;
  display: flex;
  align-items: center;
  flex: 1 1 320px;
  background: var(--surface-warm);
  border: 1px solid var(--line);
  border-radius: var(--r-md);
  padding: 0 12px;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}

.field:focus-within {
  border-color: var(--sea);
  box-shadow: 0 0 0 3px rgba(28, 107, 102, 0.14);
}

.field__icon {
  display: inline-flex;
  width: 20px;
  color: var(--muted);
  flex: none;
}

.field__icon svg {
  width: 100%;
  height: auto;
}

.field__input {
  flex: 1;
  border: none;
  background: transparent;
  padding: 13px 8px;
  color: var(--ink);
  outline: none;
}

.field__input::placeholder {
  color: var(--muted);
}

.field__clear {
  border: none;
  background: var(--line);
  color: var(--ink);
  width: 22px;
  height: 22px;
  border-radius: 50%;
  line-height: 1;
  font-size: 1rem;
  flex: none;
}

.field__clear:hover {
  background: var(--coral-soft);
}

/* --- Sort toggle --- */
.sort {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  border: 1px solid var(--line);
  background: var(--surface-warm);
  color: var(--ink);
  padding: 0 18px;
  border-radius: var(--r-md);
  font-weight: 600;
  font-size: 0.95rem;
  white-space: nowrap;
  transition: all 0.15s ease;
}

.sort:hover {
  border-color: var(--sea);
}

.sort--active {
  background: var(--sea);
  border-color: var(--sea);
  color: #fff;
}

.sort__arrow {
  font-size: 1.1rem;
  line-height: 1;
}

/* --- Price slider --- */
.slider__head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 8px;
}

.slider__label {
  font-weight: 600;
  font-size: 0.9rem;
  color: var(--ink);
}

.slider__value {
  font-family: var(--font-display);
  font-weight: 600;
  color: var(--sea);
}

.slider__input {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 6px;
  border-radius: 999px;
  background: var(--line);
  outline-offset: 6px;
}

.slider__input::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: var(--coral);
  border: 3px solid #fff;
  box-shadow: 0 2px 6px rgba(20, 48, 46, 0.25);
  cursor: pointer;
}

.slider__input::-moz-range-thumb {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: var(--coral);
  border: 3px solid #fff;
  box-shadow: 0 2px 6px rgba(20, 48, 46, 0.25);
  cursor: pointer;
}

.slider__bounds {
  display: flex;
  justify-content: space-between;
  margin-top: 6px;
  font-size: 0.8rem;
  color: var(--muted);
}

@media (max-width: 520px) {
  .sort {
    flex: 1 1 100%;
    justify-content: center;
    padding: 13px;
  }
}
</style>
