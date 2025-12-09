<template>
  <div :class="['ticket-card', { featured: ticket.featured }]" @mouseenter="hover = true" @mouseleave="hover = false">
    <h2>{{ ticket.name }}</h2>
    <p class="price">R{{ ticket.price }}</p>
    <ul>
      <li v-for="benefit in ticket.benefits" :key="benefit">{{ benefit }}</li>
    </ul>
    <div class="actions">
      <button @click="toggleFavourite" class="favourite-btn">
        {{ isFavourited ? "★ Favourited" : "☆ Favourite" }}
      </button>
      <button class="cta-btn">Notify Me</button>
    </div>
  </div>
</template>

<script>
export default {
  name: "TicketCard",
  props: {
    ticket: Object,
  },
  data() {
    return {
      isFavourited: false,
      hover: false,
    };
  },
  methods: {
    toggleFavourite() {
      this.isFavourited = !this.isFavourited;
    },
  },
};
</script>

<style scoped>
.ticket-card {
  border: 1px solid #ccc;
  border-radius: 10px;
  padding: 1.5rem;
  margin: 1rem;
  width: 280px;
  text-align: center;
  background-color: #fff;
  transition: transform 0.3s, box-shadow 0.3s;
  cursor: pointer;
}
.ticket-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
}
.ticket-card.featured {
  border: 2px solid gold;
  background-color: #fffbe6;
}
.price {
  font-weight: bold;
  font-size: 1.5rem;
  margin: 0.5rem 0;
}
ul {
  list-style: none;
  padding: 0;
  margin: 1rem 0;
}
li {
  margin: 0.3rem 0;
}
.actions {
  display: flex;
  justify-content: space-around;
  margin-top: 1rem;
}
button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: transform 0.2s;
}
button:hover {
  transform: scale(1.05);
}
.favourite-btn {
  background-color: #ffd580;
}
.cta-btn {
  background-color: #ff704d;
  color: white;
}
</style>
