<template>
  <div class="loading-screen">
    <div class="middle">
      <div class="inner">
        <img src="https://customer-assets.emergentagent.com/job_vue-app-refactor/artifacts/images/loading_new.gif" alt="Loading">
        <div style="height: 50px"></div>
        <p>Untuk tampilan terbaik gunakan Google Chrome dan matikan mode gelap</p>
      </div>
    </div>
  </div>
</template>

<script>
import { onMounted } from 'vue'

export default {
  name: 'LoadingScreen',
  emits: ['loaded'],
  setup(props, { emit }) {
    onMounted(() => {
      setTimeout(() => {
        emit('loaded')
      }, 2000)
    })
  }
}
</script>

<style scoped>
.loading-screen {
  display: table;
  height: 100vh;
  background-color: #fffffff2;
  position: fixed;
  z-index: 99999999;
  width: 100vw;
}

.middle {
  display: table-cell;
  vertical-align: middle;
}

.inner {
  margin-left: auto;
  margin-right: auto;
  width: 400px;
  max-width: 90%;
  text-align: center;
}

.inner img {
  margin: 0 auto;
  max-width: 200px;
}

.inner p {
  font-size: 12px;
  color: #000;
  padding: 0px 40px;
  margin-top: -50px;
  line-height: 14px;
}
</style>