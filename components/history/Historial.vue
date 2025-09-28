<template>
  <v-container>
    <v-row>
      <v-col>
        <Calendar />
      </v-col>
      <v-col cols="12" md="8">
        <Admin />
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
import Admin from '@/components/admin/Admin'
import Calendar from '@/components/admin/Calendar'

export default {
  components: {
    Admin,
    Calendar,
  },

  computed: {
    merchant() {
      return this.$store.state.merchant
    },
  },

  async created() {
    await this.$store.dispatch('setMerchant')
    await this.$store.dispatch('order/getOrders')
  },
}
</script>
