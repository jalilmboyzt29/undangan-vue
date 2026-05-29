<template>
  <div class="quotes-section">
    <div class="container">
      <div class="quote-box" data-aos="zoom-in">
        <p>{{ quote.text }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'QuotesSection',
  props: {
    quote: {
      type: Object,
      default: () => ({
        text: '',
        verse: ''
      })
    }
  }
}
</script>

<style scoped>
.quotes-section {
  background-color: #f4f2e9;
  padding: 40px 20px;
  text-align: center;
}

.container {
  max-width: 850px;
  margin: 0 auto;
}

.quote-box {
  padding: 30px 20px;
  border-radius: 10px;
  background-color: #fff;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.quote-box p {
  font-size: 14px;
  line-height: 1.8;
  color: #5C4033;
  font-style: italic;
}
</style>