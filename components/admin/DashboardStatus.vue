<template>
  <v-card>
    <v-card-title>Estado de los Pedidos de Hoy</v-card-title>
    <v-card-text>
      <v-list dense>
        <v-list-item>
          <v-list-item-icon>
            <v-icon color="blue">mdi-calendar-today</v-icon>
          </v-list-item-icon>
          <v-list-item-content>
            <v-list-item-title>Total del Día</v-list-item-title>
          </v-list-item-content>
          <v-list-item-action>
            <span class="font-weight-bold">{{ totalToday }}</span>
          </v-list-item-action>
        </v-list-item>

        <v-list-item>
          <v-list-item-icon>
            <v-icon color="green">mdi-check-circle</v-icon>
          </v-list-item-icon>
          <v-list-item-content>
            <v-list-item-title>Entregado</v-list-item-title>
          </v-list-item-content>
          <v-list-item-action>
            <span class="font-weight-bold">{{ deliveredCount }}</span>
          </v-list-item-action>
        </v-list-item>

        <v-list-item>
          <v-list-item-icon>
            <v-icon color="yellow">mdi-alert</v-icon>
          </v-list-item-icon>
          <v-list-item-content>
            <v-list-item-title>Pendiente</v-list-item-title>
          </v-list-item-content>
          <v-list-item-action>
            <span class="font-weight-bold">{{ pendingCount }}</span>
          </v-list-item-action>
        </v-list-item>

        <v-list-item>
          <v-list-item-icon>
            <v-icon color="red">mdi-cancel</v-icon>
          </v-list-item-icon>
          <v-list-item-content>
            <v-list-item-title>Cancelado</v-list-item-title>
          </v-list-item-content>
          <v-list-item-action>
            <span class="font-weight-bold">{{ cancelledCount }}</span>
          </v-list-item-action>
        </v-list-item>
      </v-list>

      <div class="mt-4">
        <v-progress-linear
          :value="progressPercentage"
          color="green"
          height="20"
          rounded
        >
          <template #default="{ value }">
            <strong>{{ Math.ceil(value) }}% Completado</strong>
          </template>
        </v-progress-linear>
      </div>
    </v-card-text>
  </v-card>
</template>

<script>
export default {
  computed: {
    todaysOrders() {
      return this.$store.state.order.filtered
    },
    pendingCount() {
      return this.todaysOrders.filter((order) => order.status === 'Pendiente')
        .length
    },
    deliveredCount() {
      return this.todaysOrders.filter((order) => order.status === 'Entregado')
        .length
    },
    cancelledCount() {
      return this.todaysOrders.filter((order) => order.status === 'Cancelado')
        .length
    },
    totalToday() {
      return this.todaysOrders.length
    },
    progressPercentage() {
      if (this.totalToday === 0) return 0
      return (this.deliveredCount / this.totalToday) * 100
    },
  },
}
</script>
