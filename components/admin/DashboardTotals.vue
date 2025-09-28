<template>
  <v-row>
    <v-col cols="6" sm="6" md="4">
      <v-card>
        <v-card-title>
          <v-icon color="green" class="mr-2">mdi-cash-multiple</v-icon>
          <span class="text-subtitle-1">Total (Hoy)</span>
        </v-card-title>
        <v-card-text class="text-h5 font-weight-bold">
          ${{ totalSalesToday }}
        </v-card-text>
      </v-card>
    </v-col>
    <v-col cols="6" sm="6" md="4">
      <v-card>
        <v-card-title>
          <v-icon color="purple" class="mr-2">mdi-cash-check</v-icon>
          <span class="text-subtitle-1">Deseado (Hoy)</span>
        </v-card-title>
        <v-card-text class="text-h5 font-weight-bold">
          ${{ totalChargedToday }}
        </v-card-text>
      </v-card>
    </v-col>
    <v-col cols="12" sm="6" md="4">
      <v-card>
        <v-card-title>
          <v-icon color="yellow" class="mr-2">mdi-calendar-month</v-icon>
          <span class="text-subtitle-1">Total del Mes</span>
        </v-card-title>
        <v-card-text class="text-h5 font-weight-bold">
          ${{ totalMonth }}
        </v-card-text>
      </v-card>
    </v-col>
    <v-col cols="12" sm="6" md="4">
      <v-card>
        <v-card-title>
          <v-icon color="red" class="mr-2">mdi-calendar-star</v-icon>
          <span class="text-subtitle-1">Total del Año</span>
        </v-card-title>
        <v-card-text class="text-h5 font-weight-bold">
          ${{ totalYear }}
        </v-card-text>
      </v-card>
    </v-col>
    <!-- <v-col cols="12" sm="6" md="4">
      <v-card>
        <v-card-title>
          <v-icon color="blue" class="mr-2">mdi-target</v-icon>
          <span class="text-subtitle-1">Monto Deseado</span>
        </v-card-title>
        <v-card-text class="text-h5 font-weight-bold"> $15000.00 </v-card-text>
      </v-card>
    </v-col> -->
  </v-row>
</template>

<script>
export default {
  computed: {
    orders() {
      return this.$store.state.order.orders
    },
    todaysOrders() {
      return this.$store.state.order.filtered
    },
    totalSalesToday() {
      return this.todaysOrders.reduce((sum, order) => {
        if (
          order.status === 'Entregado' ||
          (order.status === 'Pendiente' && order.paid)
        ) {
          return sum + parseFloat(order.total) || 0
        }
        console.log(sum)
        return sum
      }, 0)
    },
    totalChargedToday() {
      return this.todaysOrders.reduce((sum, order) => {
        if (order.status === 'Pendiente' || order.status === 'Entregado') {
          return sum + parseFloat(order.total) || 0
        }
        return sum
      }, 0)
    },
    totalMonth() {
      const today = new Date()
      const currentMonth = today.getMonth()
      return this.orders.reduce((sum, order) => {
        const orderDate = new Date(order.deliveryDate)
        if (orderDate.getMonth() === currentMonth && order.paid === true) {
          return sum + parseFloat(order.total) || 0
        }
        return sum
      }, 0)
    },
    totalYear() {
      const currentYear = new Date().getFullYear()
      return this.orders.reduce((sum, order) => {
        const orderDate = new Date(order.deliveryDate)
        if (orderDate.getFullYear() === currentYear && order.paid === true) {
          return sum + parseFloat(order.total) || 0
        }
        return sum
      }, 0)
    },
  },
}
</script>
