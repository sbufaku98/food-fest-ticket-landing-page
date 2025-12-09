<template>
  <div id="app">
    <HeaderSection />
    <div class="tickets-container">
      <TicketCard
        v-for="ticket in tickets"
        :key="ticket.id"
        :ticket="ticket"
      />
    </div>
  </div>
</template>

<script>
import HeaderSection from "./components/HeaderSection.vue";
import TicketCard from "./components/TicketCard.vue";
import { tickets } from "./data/tickets";

export default {
  name: "App",
  components: { HeaderSection, TicketCard },
  data() {
    return { tickets };
  },
};
</script>

<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background-color: #f9f9f9;
}

/* Responsive tickets layout */
.tickets-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  padding: 2rem 1rem;
}

/* Mobile adjustments */
@media (max-width: 600px) {
  .tickets-container {
    flex-direction: column;
    align-items: center;
  }
}
</style>
