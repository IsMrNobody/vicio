<template>
  <v-container>
    <div v-if="history">
      <v-row>
        <v-col cols="12" md="4">
          <Calendar />
        </v-col>
      </v-row>
      <v-row>
        <v-col cols="12">
          <DashboardTotals />
          <DashboardStatus class="mt-4 mb-8" />
        </v-col>
      </v-row>
    </div>
    <v-col v-else sm="4" cols class="mx-auto">
      <v-text-field
        v-model="pass"
        label="Contraseña"
        outlined
        @keyup.enter="password"
      ></v-text-field>
    </v-col>
  </v-container>
</template>

<script>
import DashboardTotals from '@/components/admin/DashboardTotals'
import DashboardStatus from '@/components/admin/DashboardStatus'
import Calendar from '@/components/admin/Calendar'

export default {
  components: {
    DashboardTotals,
    DashboardStatus,
    Calendar,
  },
  layout: 'admin',
  data() {
    return {
      pass: '',
      history: false,
    }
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
  methods: {
    password() {
      if (this.pass === this.merchant.pass) {
        this.history = true
      } else {
        alert('Debes ingresar la contraseña correcta')
      }
    },
  },
}
</script>

<style></style>
