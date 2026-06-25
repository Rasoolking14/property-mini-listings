<template>
  <article class="card" :class="{ 'card--unavailable': !property.available }">
    <div class="card__media">
      <!-- Real photo when it loads; themed gradient fallback if it fails -->
      <img
        v-if="!imageFailed"
        :src="property.image"
        :alt="`${property.title} in ${property.location}`"
        class="card__img"
        loading="lazy"
        @error="imageFailed = true"
      />
      <div v-else class="card__img card__img--fallback" :class="fallbackClass">
        <span class="card__fallback-type">{{ property.type }}</span>
      </div>

      <!-- Type chip -->
      <span class="card__type">{{ property.type }}</span>

      <!-- Conditional availability ribbon -->
      <span v-if="!property.available" class="card__ribbon">Not available</span>

      <!-- Favourite toggle -->
      <button
        type="button"
        class="card__fav"
        :class="{ 'card__fav--on': isFavourite }"
        :aria-pressed="isFavourite"
        :aria-label="
          isFavourite
            ? `Remove ${property.title} from favourites`
            : `Save ${property.title} to favourites`
        "
        @click="$emit('toggle-favourite', property.id)"
      >
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path
            d="M12 20.7l-1.45-1.32C5.4 14.74 2 11.66 2 7.9 2 5.1 4.2 3 7 3c1.74 0 3.41.81 4.5 2.09C12.59 3.81 14.26 3 16 3c2.8 0 5 2.1 5 4.9 0 3.76-3.4 6.84-8.55 11.49L12 20.7z"
          />
        </svg>
      </button>
    </div>

    <div class="card__body">
      <div class="card__location">
        <svg viewBox="0 0 16 16" aria-hidden="true" class="card__pin">
          <path
            d="M8 1a4.5 4.5 0 00-4.5 4.5C3.5 9 8 15 8 15s4.5-6 4.5-9.5A4.5 4.5 0 008 1zm0 6.2a1.7 1.7 0 110-3.4 1.7 1.7 0 010 3.4z"
            fill="currentColor"
          />
        </svg>
        {{ property.location }}
      </div>

      <h3 class="card__title">{{ property.title }}</h3>

      <p class="card__meta">
        {{ property.beds }} bed{{ property.beds > 1 ? 's' : '' }}
        <span aria-hidden="true">·</span>
        {{ property.baths }} bath{{ property.baths > 1 ? 's' : '' }}
      </p>

      <div class="card__footer">
        <p class="card__price">
          <strong>{{ formattedPrice }}</strong>
          <span class="card__per">/ night</span>
        </p>
        <span
          class="card__status"
          :class="property.available ? 'is-open' : 'is-closed'"
        >
          {{ property.available ? 'Available' : 'Booked' }}
        </span>
      </div>
    </div>
  </article>
</template>

<script>
export default {
  name: 'PropertyCard',
  props: {
    property: { type: Object, required: true },
    isFavourite: { type: Boolean, default: false }
  },
  emits: ['toggle-favourite'],
  data() {
    return {
      imageFailed: false
    }
  },
  computed: {
    formattedPrice() {
      return 'R' + this.property.price.toLocaleString('en-ZA')
    },
    // Pick a stable fallback gradient from the property type
    fallbackClass() {
      const map = {
        Penthouse: 'fb--penthouse',
        Villa: 'fb--villa',
        Apartment: 'fb--apartment',
        Studio: 'fb--studio',
        Loft: 'fb--loft',
        Cottage: 'fb--cottage'
      }
      return map[this.property.type] || 'fb--studio'
    }
  }
}
</script>

<style scoped>
.card {
  display: flex;
  flex-direction: column;
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--r-lg);
  overflow: hidden;
  box-shadow: var(--shadow-card);
  transition: transform 0.22s ease, box-shadow 0.22s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lift);
}

.card--unavailable {
  opacity: 0.92;
}

/* --- Media --- */
.card__media {
  position: relative;
  aspect-ratio: 4 / 3;
  background: var(--surface-warm);
}

.card__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.card--unavailable .card__img {
  filter: grayscale(0.55) brightness(0.96);
}

.card__img--fallback {
  display: flex;
  align-items: flex-end;
  justify-content: flex-start;
  padding: 16px;
}

.card__fallback-type {
  font-family: var(--font-display);
  font-size: 1.4rem;
  color: rgba(255, 255, 255, 0.92);
  font-weight: 600;
}

/* type-themed fallback gradients */
.fb--penthouse { background: linear-gradient(135deg, #0f4b47, #1c6b66); }
.fb--villa { background: linear-gradient(135deg, #355c43, #6a9a6f); }
.fb--apartment { background: linear-gradient(135deg, #2a6f7c, #4ca0a0); }
.fb--studio { background: linear-gradient(135deg, #b25c3e, #e26a4b); }
.fb--loft { background: linear-gradient(135deg, #5a4632, #8a7250); }
.fb--cottage { background: linear-gradient(135deg, #356d8c, #69a6c2); }

/* --- Overlays --- */
.card__type {
  position: absolute;
  top: 12px;
  left: 12px;
  background: rgba(20, 48, 46, 0.78);
  color: #fff;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  padding: 5px 10px;
  border-radius: 999px;
  backdrop-filter: blur(4px);
}

.card__ribbon {
  position: absolute;
  top: 18px;
  right: -34px;
  transform: rotate(45deg);
  background: var(--ink);
  color: #fff;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  padding: 5px 44px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}

.card__fav {
  position: absolute;
  bottom: 12px;
  right: 12px;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  background: rgba(255, 255, 255, 0.92);
  display: grid;
  place-items: center;
  box-shadow: 0 4px 12px rgba(20, 48, 46, 0.18);
  transition: transform 0.15s ease, background 0.15s ease;
}

.card__fav:hover {
  transform: scale(1.08);
}

.card__fav svg {
  width: 20px;
  height: 20px;
  fill: none;
  stroke: var(--coral);
  stroke-width: 1.8;
  transition: fill 0.18s ease, transform 0.18s ease;
}

.card__fav--on {
  background: #fff;
}

.card__fav--on svg {
  fill: var(--coral);
  stroke: var(--coral);
  animation: pop 0.28s ease;
}

@keyframes pop {
  0% { transform: scale(0.7); }
  55% { transform: scale(1.25); }
  100% { transform: scale(1); }
}

/* --- Body --- */
.card__body {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 16px 18px 18px;
  flex: 1;
}

.card__location {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--sea);
  letter-spacing: 0.01em;
}

.card__pin {
  width: 13px;
  height: 13px;
}

.card__title {
  font-size: 1.18rem;
  line-height: 1.2;
}

.card__meta {
  margin: 0;
  font-size: 0.85rem;
  color: var(--muted);
}

.card__footer {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-top: auto;
  padding-top: 12px;
}

.card__price strong {
  font-family: var(--font-display);
  font-size: 1.3rem;
  color: var(--ink);
}

.card__per {
  font-size: 0.8rem;
  color: var(--muted);
  margin-left: 2px;
}

.card__status {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  padding: 4px 9px;
  border-radius: 999px;
}

.is-open {
  background: rgba(28, 107, 102, 0.12);
  color: var(--sea-deep);
}

.is-closed {
  background: rgba(20, 48, 46, 0.08);
  color: var(--muted);
}
</style>
