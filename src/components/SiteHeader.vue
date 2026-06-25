<template>
  <header class="masthead">
    <div class="shell masthead__inner">
      <div class="brand">
        <span class="brand__mark" aria-hidden="true">
          <!-- Stylised Table Mountain + Lion's Head: the Cape Town skyline -->
          <svg viewBox="0 0 64 40" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path
              d="M2 38 L2 26 Q9 25 13 18 Q15 14 18 14 L44 14 Q47 14 49 18 L54 9 L59 18 Q62 24 62 38 Z"
              fill="currentColor"
            />
          </svg>
        </span>
        <span class="brand__name">
          Homes <span class="brand__amp">&amp;</span> Beyond
        </span>
      </div>

      <p class="tagline">Curated short-term stays across the Mother City.</p>

      <div class="tally" role="status" aria-live="polite">
        <span class="tally__item">
          <strong>{{ total }}</strong> stays curated
        </span>
        <span class="tally__dot" aria-hidden="true">·</span>
        <span class="tally__item tally__item--live">
          <strong>{{ available }}</strong> available now
        </span>
      </div>
    </div>

    <!-- Signature: a hand-drawn Table Mountain ridgeline anchoring the band -->
    <svg
      class="ridge"
      viewBox="0 0 1440 80"
      preserveAspectRatio="none"
      aria-hidden="true"
    >
      <path
        d="M0,80 L0,52 C120,50 210,46 280,30 C320,21 360,20 392,20 L880,20 C918,20 952,24 980,38 L1040,8 L1110,38 C1160,56 1230,60 1320,58 C1370,57 1410,55 1440,52 L1440,80 Z"
        fill="var(--sand)"
      />
    </svg>
  </header>
</template>

<script>
export default {
  name: 'SiteHeader',
  props: {
    total: { type: Number, required: true },
    available: { type: Number, required: true }
  }
}
</script>

<style scoped>
.masthead {
  position: relative;
  background:
    radial-gradient(120% 140% at 80% -20%, #2a857f 0%, transparent 55%),
    linear-gradient(160deg, var(--sea-deep) 0%, var(--sea) 100%);
  color: #f3efe6;
  padding-top: 38px;
  overflow: hidden;
}

.masthead__inner {
  padding-bottom: 78px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand__mark {
  display: inline-flex;
  width: 38px;
  color: var(--coral);
}

.brand__mark svg {
  width: 100%;
  height: auto;
}

.brand__name {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: clamp(1.5rem, 4vw, 2.1rem);
  letter-spacing: -0.02em;
  line-height: 1;
}

.brand__amp {
  color: var(--coral-soft);
  font-style: italic;
}

.tagline {
  margin: 18px 0 0;
  max-width: 30ch;
  font-size: clamp(1.05rem, 3vw, 1.4rem);
  font-family: var(--font-display);
  font-weight: 400;
  color: #e6ddca;
  line-height: 1.25;
}

.tally {
  margin-top: 22px;
  display: inline-flex;
  align-items: center;
  gap: 12px;
  font-size: 0.95rem;
  color: #cfe0dc;
  letter-spacing: 0.01em;
}

.tally strong {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 1.15rem;
  color: #ffffff;
}

.tally__item--live strong {
  color: var(--coral-soft);
}

.tally__dot {
  opacity: 0.5;
}

.ridge {
  position: absolute;
  bottom: -1px;
  left: 0;
  width: 100%;
  height: 80px;
  display: block;
}

@media (max-width: 480px) {
  .tally {
    flex-wrap: wrap;
    row-gap: 4px;
  }
}
</style>
