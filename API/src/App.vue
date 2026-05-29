<script setup>
import { ref, onMounted, watch } from 'vue'


const products = ref([])
const selectedProduct = ref(null)
const searchQuery = ref('')
const loading = ref(false)
const error = ref(null)


const fetchProducts = async () => {
  loading.value = true
  error.value = null
  try {
    const response = await fetch('https://dummyjson.com/products')
    const data = await response.json()
    products.value = data.products
  } catch (err) {
    error.value = 'Failed to load products. Please try again.'
    console.error(err)
  } finally {
    loading.value = false
  }
}


const fetchProductDetails = async (id) => {
  loading.value = true
  error.value = null
  try {
    const response = await fetch(`https://dummyjson.com/products/${id}`)
    const data = await response.json()
    selectedProduct.value = data

    window.scrollTo({ top: 0, behavior: 'smooth' })
  } catch (err) {
    error.value = 'Failed to load product details.'
    console.error(err)
  } finally {
    loading.value = false
  }
}


let searchTimeout = null
watch(searchQuery, (newQuery) => {
  clearTimeout(searchTimeout)
  

  searchTimeout = setTimeout(async () => {
    loading.value = true
    try {
      const response = await fetch(`https://dummyjson.com/products/search?q=${newQuery}`)
      const data = await response.json()
      products.value = data.products
    } catch (err) {
      error.value = 'Search failed. Please try again.'
      console.error(err)
    } finally {
      loading.value = false
    }
  }, 300)
})


onMounted(() => {
  fetchProducts()
})
</script>

<template>
  <div class="app-container">
    <header class="navbar">
      <div class="navbar-brand">ProductStore</div>
      <div class="search-container">
        <input 
          v-model="searchQuery" 
          type="text" 
          placeholder="Search products..." 
          class="search-input"
        />
      </div>
    </header>

    <main class="content">
      <div v-if="loading" class="status-message">Loading data...</div>
      <div v-if="error" class="status-message error">{{ error }}</div>

      <section v-if="selectedProduct" class="detail-section">
        <div class="detail-card">
          <button @click="selectedProduct = null" class="close-btn">← Back to gallery</button>
          <div class="detail-grid">
            <img :src="selectedProduct.thumbnail" :alt="selectedProduct.title" class="detail-img" />
            <div class="detail-info">
              <h2>{{ selectedProduct.title }}</h2>
              <p class="detail-price">${{ selectedProduct.price }}</p>
              <p class="detail-desc">{{ selectedProduct.description }}</p>
              <div class="detail-meta">
                <span><strong>Brand:</strong> {{ selectedProduct.brand || 'N/A' }}</span>
                <span><strong>Rating:</strong> ⭐ {{ selectedProduct.rating }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="products-section">
        <h2 class="section-title">
          {{ searchQuery ? `Search Results for "${searchQuery}"` : 'All Products' }}
        </h2>
        
        <div v-if="products.length === 0 && !loading" class="no-results">
          No products found. Try a different search term!
        </div>

        <div class="products-grid">
          <div 
            v-for="product in products" 
            :key="product.id" 
            class="product-card"
            @click="fetchProductDetails(product.id)"
          >
            <div class="img-wrapper">
              <img :src="product.thumbnail" :alt="product.title" />
            </div>
            <div class="product-info">
              <h3>{{ product.title }}</h3>
              <p class="product-desc">{{ product.description }}</p>
              <div class="card-footer">
                <span class="price">${{ product.price }}</span>
                <button class="view-btn">View Details</button>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
/* Global Layout Resets & Variables */
.app-container {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #121212;
  color: #e0e0e0;
  min-height: 100vh;
  margin: 0;
  padding-bottom: 3rem;
}


.navbar {
  background-color: #10b981; 
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  position: sticky;
  top: 0;
  z-index: 100;
}

.navbar-brand {
  font-size: 1.5rem;
  font-weight: bold;
  color: #ffffff;
}

.search-container {
  flex-grow: 0;
  width: 300px;
}

.search-input {
  width: 100%;
  padding: 0.6rem 1rem;
  border: none;
  border-radius: 20px;
  font-size: 0.95rem;
  background-color: #ffffff;
  color: #333333;
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.1);
  outline: none;
  transition: all 0.2s ease;
}

.search-input:focus {
  box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.5);
}


.content {
  max-width: 1200px;  
  width: 100%;        
  margin: 2rem auto;  
  padding: 0 1rem;    
  box-sizing: border-box;
}

.section-title {
  margin-bottom: 1.5rem;
  font-size: 1.75rem;
  border-left: 4px solid #10b981;
  padding-left: 0.5rem;
}

/* Single Product Detail View */
.detail-section {
  margin-bottom: 3rem;
}

.detail-card {
  background-color: #1e1e1e;
  border-radius: 12px;
  padding: 2rem;
  border: 1px solid #333;
}

.close-btn {
  background: none;
  border: none;
  color: #10b981;
  font-size: 1rem;
  cursor: pointer;
  margin-bottom: 1.5rem;
  padding: 0;
}

.close-btn:hover {
  text-decoration: underline;
}

.detail-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
}

@media (min-width: 768px) {
  .detail-grid {
    grid-template-columns: 1fr 1fr;
  }
}

.detail-img {
  width: 100%;
  max-height: 400px;
  object-fit: contain;
  background-color: #2a2a2a;
  border-radius: 8px;
}

.detail-info h2 {
  margin-top: 0;
  font-size: 2rem;
}

.detail-price {
  font-size: 1.75rem;
  color: #10b981;
  font-weight: bold;
  margin: 1rem 0;
}

.detail-desc {
  line-height: 1.6;
  color: #b3b3b3;
  margin-bottom: 1.5rem;
}

.detail-meta {
  display: flex;
  gap: 2rem;
  border-top: 1px solid #333;
  padding-top: 1rem;
  color: #aaa;
}

/* Product Responsive Grid View */
.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); /* Set to 220px to allow 3 items */
  gap: 2rem;
}

.product-card {
  background-color: #1e1e1e;
  border-radius: 8px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  cursor: pointer;
  border: 1px solid #2a2a2a;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(0,0,0,0.5);
  border-color: #10b981;
}

.img-wrapper {
  background-color: #2a2a2a;
  height: 200px;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

.img-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.product-info {
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.product-info h3 {
  margin: 0 0 0.5rem 0;
  font-size: 1.2rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.product-desc {
  font-size: 0.9rem;
  color: #aaa;
  line-height: 1.4;
  margin: 0 0 1.5rem 0;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.card-footer {
  margin-top: auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.price {
  font-size: 1.25rem;
  font-weight: bold;
  color: #10b981;
}

.view-btn {
  background-color: #2a2a2a;
  color: #fff;
  border: 1px solid #444;
  padding: 0.5rem 0.8rem;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.product-card:hover .view-btn {
  background-color: #10b981;
  border-color: #10b981;
}


.status-message {
  text-align: center;
  font-size: 1.2rem;
  margin: 2rem 0;
}
.status-message.error {
  color: #ef4444;
}
.no-results {
  text-align: center;
  color: #888;
  margin-top: 3rem;
}
</style>

<!-- --AI help------ -->


<!-- <template>
  <div class="container">
      <div class="search">
          <input type="search" placeholder="Seacrch Product.........">
      </div>
    </div>

    <div class="product">
        <div class="card">
            <img src="https://cdn.dummyjson.com/product-images/beauty/essence-mascara-lash-princess/thumbnail.webp" alt="Essence Mascara Lash Princess">
            <h3 class="title">Essence Mascara Lash Princess</h3>           
            <strong>$9.99</strong>
        </div>
        <div class="card">
            <img src="https://cdn.dummyjson.com/product-images/beauty/eyeshadow-palette-with-mirror/thumbnail.webp" alt="Eyeshadow Palette with Mirror">            
            <h3 class="title">Eyeshadow Palette with Mirror</h3>
            <strong>$19.99</strong>
        </div>
        <div class="card">
            <img src="https://cdn.dummyjson.com/product-images/beauty/powder-canister/thumbnail.webp" alt="Powder Canister">            
            <h3 class="title">Powder Canister</h3>           
             <strong>$14.99</strong>
        </div>
        <div class="card">
           <img src="https://cdn.dummyjson.com/product-images/beauty/red-lipstick/thumbnail.webp" alt="Red Lipstick">
            <h3 class="title">Essence Mascara Lash Princess</h3>           
            <strong>$12.99</strong>
        </div>
        <div class="card">
           <img src="https://cdn.dummyjson.com/product-images/beauty/red-nail-polish/thumbnail.webp" alt="Red Nail Polish">
            <h3 class="title">Red Nail Polish</h3>          
            <strong>$8.99</strong>
        </div>
        <div class="card">
            <img src="https://cdn.dummyjson.com/product-images/fragrances/calvin-klein-ck-one/thumbnail.webp" alt="Calvin Klein CK One">
            <h3 class="title">Calvin Klein CK One</h3>           
            <strong>$49.99</strong>
        </div>
       

    </div>
</template> 


<style>
.container{
    width: 1200px;
    /* height: auto; */
    margin: auto;

}
.search{
    width: 1200px;
    height: 50px;
    font-size: 30px;
    /* background-color: aqua; */
    
}
.search input{
    outline: none;
     border: none;
     font-size: 20px;
     margin-top: 20px;
}

.product{
    width: 1200px;
    height: 380px;
    /* background-color: red; */
    margin: 30px auto;
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
    
}

 .card{
    width: calc(1156px/3);
    height: 380px;
    /* background-color: yellowgreen; */
    border-radius: 8px;
    border: 1px solid black;
    /* display: flex; */
    gap: 30px;
 }
.card img{
    width: 250px;
    height: 280px;
    border-radius: 8px;
    object-fit: cover;
}
h3{
   font-size: 20px;
    margin-left: 20px;
    margin-top: 20px;
}
strong{
    color: red;
    margin-left: 20px;
    margin-top: 20px;
}
</style> -->

<!-- bymyself -->