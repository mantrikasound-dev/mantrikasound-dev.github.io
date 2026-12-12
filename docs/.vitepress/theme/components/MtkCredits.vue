<template>
  <div class="mtk-credits">
    <p>© 2026 Mantrika Sound. All rights reserved.</p>
    <a href="https://www.kfrlib.com/" target="_blank" rel="noopener">Mantrika Tools Uses KFR – C++ DSP library</a>
  </div>
</template>

<style scoped>
.mtk-credits {
  text-align: center;
  text-wrap: balance;
  font-size: 0.8rem;
  line-height: 1.6;
  color: var(--text-secondary, var(--vp-c-text-2));
}

.mtk-credits p { margin: 0; }

.mtk-credits a {
  display: inline-block;
  margin-top: 0.25rem;
  color: inherit;
  text-decoration: underline;
  text-underline-offset: 3px;
}

.mtk-credits a:hover,
.mtk-credits a:focus-visible {
  color: var(--text-primary, var(--vp-c-text-1));
}
</style>
