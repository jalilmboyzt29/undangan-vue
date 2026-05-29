ls
<template>
  <div id="wedding-invitation" class="mob-con">
    <!-- Loading Screen -->
    <LoadingScreen v-if="isLoading" @loaded="handleLoaded" />
    
    <!-- Cover Page (Pembuka) -->
    <CoverPage 
      v-if="!isOpened" 
      :guest-name="guestName"
      @open="openInvitation" 
    />
    
    <!-- Main Content -->
    <div v-show="isOpened" id="page">
      <!-- Hero Slider Section -->
      <HeroSlider :slides="heroSlides" />
      
      <!-- Quotes Section -->
      <QuotesSection :quote="openingQuote" />
      
      <!-- Couple Info -->
      <CoupleInfo :bride="bride" :groom="groom" />
      
      <!-- Event Details with Countdown -->
      <EventDetails :events="events" />
      
      <!-- Gallery -->
      <Gallery :images="galleryImages" />
      
      <!-- RSVP & Wishes -->
      <RsvpSection @submit="handleRsvpSubmit" />
      
      <!-- Gift Section -->
      <GiftSection :accounts="bankAccounts" @open-gift-modal="showGiftModal = true" />
      
      <!-- Footer -->
      <Footer :couple-names="coupleNames" :closing-message="closingMessage" />
    </div>
    
    <!-- Gift Modal -->
    <GiftModal 
      v-if="showGiftModal" 
      :gifts="availableGifts"
      @close="showGiftModal = false" 
    />
    
    <!-- Bottom Navigation -->
    <BottomNav 
      v-if="isOpened"
      :is-playing="isPlaying"
      @toggle-music="toggleMusic"
      @navigate="scrollToSection"
    />
    
    <!-- Background Music -->
    <audio ref="bgMusic" loop>
      <source :src="backgroundMusic" type="audio/mpeg">
    </audio>
  </div>
</template>

<script>
import { ref, reactive, onMounted } from 'vue'
import axios from 'axios'
import LoadingScreen from './components/LoadingScreen.vue'
import CoverPage from './components/CoverPage.vue'
import HeroSlider from './components/HeroSlider.vue'
import QuotesSection from './components/QuotesSection.vue'
import CoupleInfo from './components/CoupleInfo.vue'
import EventDetails from './components/EventDetails.vue'
import Gallery from './components/Gallery.vue'
import RsvpSection from './components/RsvpSection.vue'
import GiftSection from './components/GiftSection.vue'
import GiftModal from './components/GiftModal.vue'
import Footer from './components/Footer.vue'
import BottomNav from './components/BottomNav.vue'

export default {
  name: 'App',
  components: {
    LoadingScreen,
    CoverPage,
    HeroSlider,
    QuotesSection,
    CoupleInfo,
    EventDetails,
    Gallery,
    RsvpSection,
    GiftSection,
    GiftModal,
    Footer,
    BottomNav
  },
  setup() {
    const isLoading = ref(true)
    const isOpened = ref(false)
    const isPlaying = ref(false)
    const showGiftModal = ref(false)
    const bgMusic = ref(null)
    const guestName = ref('Yth. -')
    
    // Wedding Data
    const coupleNames = 'Raul & Jesika'
    const backgroundMusic = '/music/wedding-song.mp3' // Add your music file
    
    const openingQuote = {
      text: 'Matius 19:6 – "Demikianlah mereka bukan lagi dua, melainkan satu. Karena itu, apa yang telah dipersatukan Allah, tidak boleh diceraikan manusia."',
      verse: 'Matius 19:6'
    }
    
    const groom = {
      fullName: 'Vixion Raul Toli',
      nickname: 'Raul',
      photo: 'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/1704776813foto_pria.jpg',
      child: 'Putra Bungsu dari Pasangan',
      father: 'Bapak Pakilaus Toli',
      mother: 'Ibu Rosmiyanti Taduminggir',
      instagram: ''
    }
    
    const bride = {
      fullName: 'Jesika Putri Katiandagho',
      nickname: 'Jesika',
      photo: 'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/1704776813foto_wanita.jpg',
      child: 'Putri Sulung dari Pasangan',
      father: 'Bapak Milton Cris Katiandagho',
      mother: 'Ibu Jeane Pingkan Kaitimu',
      instagram: ''
    }
    
    const events = [
      {
        name: 'Pemberkatan Nikah',
        date: 'Jumat, 19 Januari 2024',
        time: 'Pukul 13:00 WITA Sampai Selesai',
        venue: 'Gereja Gmim Solafide Girian Indah',
        mapLink: 'https://maps.app.goo.gl/p5actBQyeukwjR9K8',
        countdown: new Date('2024-01-19T13:00:00')
      },
      {
        name: 'Resepsi Pernikahan',
        date: 'Jumat, 19 Januari 2024',
        time: 'Pukul 17:00 WITA Sampai Selesai',
        venue: 'Lorong Gereja GKPMI SILOAM, Girian Indah, Kota Bitung, Sulawesi Utara',
        mapLink: 'https://maps.app.goo.gl/u1stNL2H4iR3VvmL9',
        countdown: new Date('2024-01-19T17:00:00')
      }
    ]
    
    const heroSlides = [
      'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/01704780279.jpg',
      'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/01704780291.jpg',
      'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/01704780301.jpg'
    ]
    
    const galleryImages = [
      'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/galery/01704780279.jpg',
      'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/galery/01704780291.jpg',
      'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/galery/01704780301.jpg',
      'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/galery/11704780279.jpg',
      'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/galery/01704780406.jpg',
      'https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/galery/21704780279.jpg'
    ]
    
    const bankAccounts = [
      {
        bank: 'BRI',
        logo: 'https://customer-assets.emergentagent.com/job_vue-app-refactor/artifacts/images/bri.svg',
        accountNumber: '709001022091500',
        accountName: 'Vixion Raul Toli'
      },
      {
        bank: 'BCA',
        logo: 'https://customer-assets.emergentagent.com/job_vue-app-refactor/artifacts/images/bca.svg',
        accountNumber: '0530432327',
        accountName: 'Jesika Putri Katiandagho'
      }
    ]
    
    const availableGifts = ref([])
    
    const closingMessage = {
      title: 'Raul & Jesika',
      text: 'Merupakan Suatu Kebahagiaan dan Kehormatan bagi Kami, Apabila Bapak/Ibu/Saudara/i, Berkenan Hadir di Acara kami'
    }
    
    // Methods
    const handleLoaded = () => {
      isLoading.value = false
    }
    
    const openInvitation = () => {
      isOpened.value = true
      // Auto play music after open
      setTimeout(() => {
        playMusic()
      }, 500)
    }
    
    const playMusic = () => {
      if (bgMusic.value) {
        bgMusic.value.play()
        isPlaying.value = true
      }
    }
    
    const toggleMusic = () => {
      if (bgMusic.value) {
        if (isPlaying.value) {
          bgMusic.value.pause()
        } else {
          bgMusic.value.play()
        }
        isPlaying.value = !isPlaying.value
      }
    }
    
    const scrollToSection = (sectionId) => {
      const element = document.getElementById(sectionId)
      if (element) {
        element.scrollIntoView({ behavior: 'smooth' })
      }
    }
    
    const handleRsvpSubmit = async (formData) => {
      try {
        const backendUrl = import.meta.env.VITE_BACKEND_URL || 'http://localhost:8001'
        await axios.post(`${backendUrl}/api/rsvp`, formData)
        alert('Terima kasih! Konfirmasi kehadiran Anda telah diterima.')
      } catch (error) {
        console.error('Error submitting RSVP:', error)
        alert('Maaf, terjadi kesalahan. Silakan coba lagi.')
      }
    }
    
    // Get guest name from URL parameter
    onMounted(() => {
      const urlParams = new URLSearchParams(window.location.search)
      const kpd = urlParams.get('kpd')
      if (kpd) {
        guestName.value = `Yth. ${decodeURIComponent(kpd)}`
      }
    })
    
    return {
      isLoading,
      isOpened,
      isPlaying,
      showGiftModal,
      bgMusic,
      guestName,
      coupleNames,
      backgroundMusic,
      openingQuote,
      groom,
      bride,
      events,
      heroSlides,
      galleryImages,
      bankAccounts,
      availableGifts,
      closingMessage,
      handleLoaded,
      openInvitation,
      toggleMusic,
      scrollToSection,
      handleRsvpSubmit
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Golos Text', sans-serif;
  overflow-x: hidden;
  background-color: #f4f2e9;
}

#wedding-invitation {
  max-width: 500px;
  margin: 0 auto;
  position: relative;
  background-color: #f4f2e9;
}

.mob-con {
  width: 100%;
  min-height: 100vh;
}

/* Scrollbar styling */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
  background: #DAB96B;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #c5a557;
}
</style>
