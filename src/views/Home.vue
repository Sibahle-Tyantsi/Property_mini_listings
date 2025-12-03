<template>
  <div id="property-list">
    <h2>Available Properties</h2>
    <p>{{ availableCount }} properties available</p>
    
    <input v-model="searchQuery" placeholder="Search by title or location" />

    <div class="properties-grid">
      <div v-for="property in filteredProperties" :key="property.id" class="card">
        <img :src="property.image" alt="Property image" />
        <h3>{{ property.title }}</h3>
        <p>{{ property.location }}</p>
        <p>R {{ property.price }} / night</p>
        <p>Type: {{ property.type }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomeView',
  data() {
    return {
      searchQuery: '',
      properties: [
        {
          id: 1,
          title: "Oceanview Studio",
          location: "Sea Point, Cape Town",
          price: 5600,
          type: "Apartment",
          image: "https://picsum.photos/300/200?random=1"
        },
        {
          id: 2,
          title: "Mountain View Cottage",
          location: "Constantia, Cape Town",
          price: 8200,
          type: "House",
          image: "https://picsum.photos/300/200?random=2"
        },
        {
          id: 3,
          title: "City Loft",
          location: "Cape Town CBD",
          price: 4200,
          type: "Apartment",
          image: "https://picsum.photos/300/200?random=3"
        }
      ]
    };
  },
  computed: {
    // Only count available properties (if you add 'available' later)
    availableCount() {
      return this.properties.length;
    },
    filteredProperties() {
      return this.properties.filter(prop =>
        prop.title.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
        prop.location.toLowerCase().includes(this.searchQuery.toLowerCase())
      );
    }
  }
};
</script>

<style scoped>
#property-list {
  max-width: 1200px;
  margin: 0 auto;
}
.properties-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
  margin-top: 20px;
}
.card {
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 12px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}
.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 4px;
}
</style>