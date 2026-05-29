<template>
  <div class="hero-slider" id="hero-section">
    <Splide :options="splideOptions" aria-label="Wedding Photos">
      <SplideSlide v-for="(slide, index) in slides" :key="index">
        <div class="slide-image" :style="{ backgroundImage: `url(${slide})` }"></div>
      </SplideSlide>
    </Splide>
    <div class="overlay"></div>
    <div class="couple-names">
      <h1><span class="groom">Raul</span> & <span class="bride">Jesika</span></h1>
    </div>
  </div>
</template>

<script>
import { Splide, SplideSlide } from '@splidejs/vue-splide'
import '@splidejs/vue-splide/css'

export default {
  name: 'HeroSlider',
  components: {
    Splide,
    SplideSlide
  },
  props: {
    slides: {
      type: Array,
      default: () => []
    }
  },
  setup() {
    const splideOptions = {
      type: 'loop',
      autoplay: true,
      interval: 3000,
      pauseOnHover: false,
      arrows: false,
      pagination: false,
      height: '660px'
    }
    
    return {
      splideOptions
    }
  }
}
</script>

<style scoped>
.hero-slider {
  position: relative;
  width: 100%;
  height: 660px;
  overflow: hidden;
}

.slide-image {
  width: 100%;
  height: 660px;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(180deg, rgba(23, 21, 21, 0.18) 22%, rgba(23, 21, 21, 1) 100%);
  opacity: 1;
  z-index: 1;
}

.couple-names {
  position: absolute;
  bottom: 100px;
  left: 0;
  right: 0;
  z-index: 2;
  text-align: center;
  backdrop-filter: blur(2.5px);
}

.couple-names h1 {
  font-size: 43px;
  color: #f4f2e9;
  font-weight: 600;
}

.groom, .bride {
  color: #f4f2e9;
}
</style>