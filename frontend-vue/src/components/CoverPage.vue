<template>
  <div class="cover-page">
    <div class="overlay"></div>
    <div class="content">
      <div class="top-section">
        <p class="subtitle" data-aos="zoom-in">The Wedding Of</p>
        <h1 class="couple-name">Raul & Jesika</h1>
      </div>
      <div class="bottom-section">
        <p class="to-label">Kepada</p>
        <h3 class="guest-name">{{ guestName }}</h3>
        <br>
        <button @click="openInvite" class="open-button">
          <i class="fa fa-envelope"></i>
          <span>Buka Undangan</span>
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CoverPage',
  props: {
    guestName: {
      type: String,
      default: 'Yth. -'
    }
  },
  emits: ['open'],
  setup(props, { emit }) {
    const openInvite = () => {
      emit('open')
    }
    
    return {
      openInvite
    }
  }
}
</script>

<style scoped>
.cover-page {
  position: fixed;
  width: 100%;
  height: 100vh;
  z-index: 2002;
  top: 0;
  left: 0;
  background: url('https://sin1.contabostorage.com/2db3bf1e16cd47a08843bb881e39cce7:indoinvite-staging/indoinvite-staging/indoinvite-staging/nikah/upload/01704780279.jpg') center/cover;
  color: #f4f2e9;
}

.overlay {
  position: absolute;
  width: 100%;
  height: 100%;
  background: linear-gradient(180deg, rgba(23, 21, 21, 0.5) 0%, rgba(23, 21, 21, 0.8) 100%);
}

.content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
  padding: 20px;
}

.top-section {
  text-align: center;
  margin-top: 210px;
}

.subtitle {
  font-size: 18px;
  margin-bottom: 10px;
  text-transform: uppercase;
}

.couple-name {
  font-size: 43px;
  color: #f4f2e9;
  font-weight: 600;
}

.bottom-section {
  text-align: center;
  margin-bottom: 90px;
  max-width: 80%;
  margin-left: auto;
  margin-right: auto;
}

.to-label {
  font-size: 15px;
  text-align: start;
}

.guest-name {
  color: #f4f2e9;
  font-weight: 600;
  font-size: 22px;
  text-align: start;
  margin-top: 5px;
}

.open-button {
  margin: 0 auto;
  width: 72.5%;
  border-radius: 6px;
  padding: 12px 20px;
  background-color: #DAB96B;
  color: #5C4033;
  border: none;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.3s;
  text-transform: uppercase;
  font-weight: 600;
}

.open-button:hover {
  background-color: #c5a557;
  transform: scale(1.05);
}

.open-button i {
  margin-right: 8px;
  font-size: 17px;
}
</style>