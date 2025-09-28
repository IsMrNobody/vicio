<template>
  <v-row justify="center">
    <v-dialog v-model="dialog" max-width="500">
      <template #activator="{ on, attrs }">
        <v-btn
          absolute
          fab
          color="secondary"
          large
          right
          top
          dark
          v-bind="attrs"
          @click="value2(0)"
          v-on="on"
        >
          <v-icon large>mdi-plus</v-icon>
        </v-btn>
      </template>
      <v-card
        :loading="loading"
        class="mx-auto pa-0"
        style="border-radius: 18px"
      >
        <template #loader="{ isActive }">
          <v-progress-linear
            :active="isActive"
            color="secondary"
            height="4"
            indeterminate
          ></v-progress-linear>
        </template>

        <v-row no-gutters>
          <v-col cols="5" class="d-flex align-center justify-center">
            <v-img
              :src="producto.img.url"
              height="260"
              width="100%"
              cover
              class="rounded-lg"
              style="object-fit: cover"
            ></v-img>
          </v-col>
          <v-col cols="7">
            <v-card-title class="py-2 px-3 text-h6 font-weight-bold">
              {{ producto.name }}
            </v-card-title>
            <v-card-subtitle class="px-3 py-0 text-caption font-weight-medium">
              {{ chipInfo.title }}
            </v-card-subtitle>
            <v-card-text class="px-3 py-1">
              <div class="my-2 text-h6 font-weight-bold">$ {{ total }}</div>
              <div class="text-body-2 mb-1">{{ producto.description }}</div>
              <div
                v-if="chipInfo.description"
                class="mb-1 px-2 py-1 rounded-sm"
                style="background: #f5f5f7"
              >
                <span class="grey--text text--darken-2">{{
                  chipInfo.description
                }}</span>
              </div>
              <div
                v-if="producto.ingredients"
                class="mb-1 px-2 py-1 rounded-sm"
                style="background: #f5f5f7"
              >
                <span class="grey--text text--darken-2"
                  >Ingredientes: {{ producto.ingredients }}</span
                >
              </div>
            </v-card-text>
          </v-col>
        </v-row>

        <v-divider class="mx-4 mb-1"></v-divider>

        <v-card-title class="py-2 px-4 text-subtitle-2 font-weight-bold"
          >Porciones</v-card-title
        >
        <div class="px-4 mb-2">
          <v-chip-group
            v-model="selection"
            active-class="secondary white--text"
            column
            class="d-flex flex-wrap"
          >
            <v-chip
              v-for="(chip, i) in producto.portion"
              :key="i"
              @click="value2(i)"
              class="ma-1"
              small
              outlined
            >
              {{ chip.title }}
            </v-chip>
          </v-chip-group>
        </div>

        <v-card-actions class="px-4 pb-3 pt-0">
          <v-btn color="secondary" size="large" block @click="addCart()">
            Agregar al carrito
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-row>
</template>

<script>
import { success } from '~/plugins/sweetAlert'
export default {
  props: {
    producto: {
      type: Object,
      default: () => {},
    },
  },
  data() {
    return {
      selection: 0,
      dialog: false,
      chipInfo: '',
      total: 0,
      loading: false,
    }
  },
  methods: {
    value2(id) {
      const prod = this.producto.portion[id]
      this.chipInfo = prod
      const productPrice = this.producto.price
      const total = productPrice + prod.price
      this.total = total
    },
    addCart() {
      this.loading = true
      setTimeout(() => {
        const data = {
          ...this.producto,
          price: this.total,
          totalProducto: this.total,
          selectedPortion: this.chipInfo,
          cantidad: 1,
        }
        this.$store.dispatch('carrito/addToCar', data)
        this.loading = false
        this.dialog = false
        success.fire('Agregado al carrito')
      }, 1000)
    },
  },
}
</script>
