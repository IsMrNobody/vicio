<template>
  <v-text-field
    v-model="searchQuery"
    prepend-inner-icon="mdi-magnify"
    label="Buscar productos"
    outlined
    color="white"
    dense
    clearable
    class="mb-4"
    @input="search"
  ></v-text-field>
</template>

<script>
export default {
  name: 'SearchProducts',
  data() {
    return {
      searchQuery: ''
    }
  },
  methods: {
    search() {
      this.$emit('search', this.searchQuery.toLowerCase())
    }
  }
}
</script>
