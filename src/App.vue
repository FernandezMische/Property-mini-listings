<script setup>
import SearchBar from "./components/searchBar.vue";
import FilterBtn from "./components/filterBtn.vue";
import { ref, computed } from "vue";
import propertyPic5 from "./assets/property5.jpg";
import propertyPic2 from "./assets/property2.jpg";
import property7 from "./assets/property7.jpeg"
import property8 from "./assets/property8.jpg"
import AddToFavourites from "./components/addToFavourites.vue";

const searchTerm = ref("");

const sortOrder = ref("default"); // Will receive from SortBtn

const cards = ref([
  { id: 1, name: "Cape City Property", price: "R10 000 000", img: propertyPic2 },
  { id: 2, name: "Sea View Apartment", price: "R7 500 000", img: propertyPic5 },
  { id: 2, name: "Muizenberg",         price: "R15 000 000", img:property7},
    { id: 1, name: "Clifton 4th", price: "R20 000 000", img: property8 },
  { id: 2, name: "Sea View Apartment", price: "R7 500 000", img: propertyPic5 },
  { id: 2, name: "Muizenberg",         price: "R15 000 000", img:property7}
]);

const filteredCards = computed(() => {
  let result = cards.value;

  // Search filter
  if (searchTerm.value) {
    const term = searchTerm.value.toLowerCase();
    result = result.filter(
      (card) => card.name.toLowerCase().includes(term) || card.price.toLowerCase().includes(term)
    );
  }
  // Sort based on emitted order
  if (sortOrder.value === "high") {
    result = [...result].sort((a, b) => {
      const priceA = Number(a.price.replace(/[R\s]/g, "").replace(/,/g, ""));
      const priceB = Number(b.price.replace(/[R\s]/g, "").replace(/,/g, ""));
      return priceB - priceA;
    });
  } else if (sortOrder.value === "low") {
    result = [...result].sort((a, b) => {
      const priceA = Number(a.price.replace(/[R\s]/g, "").replace(/,/g, ""));
      const priceB = Number(b.price.replace(/[R\s]/g, "").replace(/,/g, ""));
      return priceA - priceB;
    });
  }

  return result;
});
</script>

<template>
  <div class="container my-4">
    <h2>Mini Listings</h2>

    <SearchBar @update:search="searchTerm = $event" />
    <FilterBtn @update:sort-order="sortOrder = $event" />
    <div class="col">
      <div id="cardDiv" class="col-md-14" v-for="card in filteredCards" :key="card.id">
        <div class="card h-100 shadow-sm">
          <img :src="card.img" class="card-img-top" :alt="card.name" />
          <div class="card-body">
            <h5 class="card-title">{{ card.name }}</h5>
            <p class="card-text">{{ card.price }}</p>
            <div id="LikeBtn">
              <AddToFavourites :cardId="card.id" @toggle="toggleFavourite" />
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
img {
  height: 300px;
  object-fit: cover;
  overflow: hidden;
}
#LikeBtn{
  position: absolute;
  bottom: 20%;
  right:5px
}
.col{
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 equal-width columns */


}
#cardDiv{
  padding: 15px 5px;
}
@media  screen and (max-width: 680px) {
.col{
  display: grid;
  grid-template-columns: repeat(1,1fr) ;


}
}
</style>
