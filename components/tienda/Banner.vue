<template>
  <div>
    <v-img width="100vw" height="220" :src="merchant.banner">
      <div class="fix mx-auto" flat>
        <v-img width="80" class="mx-auto mt-5" :src="merchant.logo"> </v-img>
        <!-- <h2>{{ merchant.name }}</h2> -->
        <h3>{{ merchant.slogan }}</h3>
        <p>{{ merchant.address }}</p>
        <!-- <p>Lunes a Domingo de 10am a 10pm</p> -->
        <!-- <p class="">Servicio de entrega a domicilio y pick up</p> -->
        <!-- <v-btn color="pink">Buy</v-btn> -->
      </div>
    </v-img>
  </div>
</template>

<script>
export default {
  props: {
    merchant: {
      type: Object,
      default: () => {},
    },
  },
}
</script>

<style>
.fix {
  height: 100%;
  text-align: center;
  max-width: 500px;
  padding-top: 20px;
  text-transform: uppercase;
  backdrop-filter: blur(20px);
  background-color: rgba(88, 11, 11, 0.245);
  -webkit-backdrop-filter: blur(20px);
}
</style>
