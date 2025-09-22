<template>
  <div>
    <div v-if="isLoading" class="loading-screen">
      <div class="loader">
        <span></span>
        <span></span>
        <span></span>
      </div>
      <p>Finding your dream home...</p>
    </div>
    <div v-else>
        <div>
          <div class="black-bg" v-if="isModalOpen">
            <div class="white-bg">
              <h4>PROMOTION</h4>
              <p>valid through 12/31/2025</p>
              <button @click="closeModal">X</button>
            </div>
          </div>
          <div class="menu">
            <!-- <a href="">Home</a>
            <a href="">Products</a>
            <a href="">About</a> -->
            <!-- use v-for -->
            <a v-for="(menu, i) in menus" :key="i" :href="'/' + menu">{{menu}}</a>
          </div>
            <!-- <div>
              <h4 class="red" :style="h4_style">{{ products[0] }} studio</h4>
              <p>$ {{ price_MV }} </p>
            </div>
            <div>
              <h4 :style="h4_style">{{ products[1] }} studio</h4>
              <p>$ {{ price_SF }} </p>
            </div>
            <div>
              <h4 :style="h4_style">{{ products[2] }} studio</h4>
              <p>$ {{ price_SC }} </p>
            </div> -->
            <!-- <div v-for="(price, product, i) in products_prices" :key="i">
              <h4>{{product}} studio</h4>
              <p>{{price}}</p>
            </div> -->

            <div class="products-grid">
              <div v-for="(product, i) in properties" :key="i" class="product-card">
                <img :src="product.image" alt="" class="room-image">
                <h4>{{product.title}}</h4>
                <p>$ {{product.price}}</p>
                <p>{{product.content}}</p>
                <div class="report-section">
                  <button @click="increase(i)">Report Scam</button>
                  <span>{{product.reported_number}} time(s) reported</span>
                </div>
              </div>
            </div>
        </div>
    </div>
  </div>
</template>

<script>

import room0 from './assets/room0.jpg'
import room1 from './assets/room1.jpg'
import room2 from './assets/room2.jpg'

import data from './post'

export default {
  name: 'App',
  data(){
    return {
      properties: data,
      isLoading: true,
      isModalOpen: true,
      price_MV : 2100,
      price_SF : 2300,
      price_SC : 1800,
      h4_style : "color: blue",
      // room_image: {
      //   width: '100%',
      //   marginTop: '40px'
      // },
      menus: ['Home', 'Shop', 'About'],
      // products : ["MV", "SF", "SC"],
      // prices : [price_MV, price_SF, price_SF], // undefined

      // objects
      // not ideal for complex object structures / API json reponse
      // products_prices : {
      //   MV: 2100,
      //   SF: 2300,
      //   SC: 1800,
      // }

      // objects in array
      // best practice
      products : [
        { name: "MV", price: 2100, reported_number: 0, img: room0},
        { name: "SF", price: 2300, reported_number: 0, img: room1},
        { name: "SC", price: 1800, reported_number: 0, img: room2},
      ],
    }
  },
  components: {
    
  },
  mounted() {

    setTimeout(() => {
      this.isLoading = false
    }, 2000)

    const saved = localStorage.getItem('reportedNumbers')
    if (saved) {
      const numbers = JSON.parse(saved)
      this.properties.forEach((p, i) => {
        p.reported_number = numbers[i] || 0
      })
    }
  },
  methods: {
    increase(i) {
      this.properties[i].reported_number++
      const numbers = this.properties.map(p => p.reported_number);
      localStorage.setItem('reportedNumbers', JSON.stringify(numbers))
    },
    closeModal() {
      this.isModalOpen = false
    }
  }
}
</script>

<style lang="scss">
body {
  margin: 0;
  font-family: Avenir, Helvetica, Arial, sans-serif;
  background: linear-gradient(to bottom, #f0f4f8, #d9e2ec);
  color: #2c3e50;
  min-height: 100vh;
}

div {
  box-sizing: border-box;
}

.loading-screen {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: #ffe5ec; // 파스텔 핑크
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 9999;

  p {
    margin-top: 20px;
    font-size: 18px;
    color: #ff5a5f;
    font-weight: bold;
  }

  .loader {
    display: flex;
    gap: 10px;

    span {
      width: 15px;
      height: 15px;
      background: #ff7b81;
      border-radius: 50%;
      display: inline-block;
      animation: bounce 0.6s infinite alternate;
      
      &:nth-child(2) {
        animation-delay: 0.2s;
      }
      &:nth-child(3) {
        animation-delay: 0.4s;
      }
    }
  }
}

@keyframes bounce {
  from {
    transform: translateY(0);
  }
  to {
    transform: translateY(-15px);
  }
}

.menu {
  background: #4a4e69;
  padding: 15px;
  border-radius: 8px;
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);

  a {
    color: white;
    text-decoration: none;
    font-weight: 500;
    padding: 8px 12px;
    border-radius: 5px;
    transition: all 0.2s;

    &:hover {
      background: #9a8c98;
      color: #fff;
    }
  }
}

.black-bg {
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  position: fixed;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  z-index: 1000;
  animation: fadeIn 0.2s ease-in;
}

.white-bg {
  position: relative;
  width: 400px;
  max-width: 90%;
  background: #fff;
  border-radius: 15px;
  padding: 30px 25px 25px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.35);
  text-align: center;
  animation: slideUp 0.3s ease-out;

  h4 {
    margin-top: 0;
    font-size: 24px;
    color: #222;
  }

  p {
    font-size: 16px;
    color: #555;
    margin-bottom: 20px;
  }

  button {
    position: absolute;
    top: 15px;
    right: 15px;
    background: transparent;
    border: none;
    font-size: 26px;
    font-weight: bold;
    cursor: pointer;
    color: #aaa;
    transition: all 0.2s;

    &:hover {
      color: #ff5a5f;
      transform: scale(1.2);
    }
  }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideUp {
  from { transform: translateY(30px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

// Product Grid Layout
.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 25px;
  padding: 0 20px 40px;
  justify-items: center;
}

.product-card {
  background: #fff;
  border-radius: 15px;
  padding: 20px;
  width: 100%;
  max-width: 350px;
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
  text-align: center;
  transition: transform 0.3s, box-shadow 0.3s;

  &:hover {
    transform: translateY(-7px);
    box-shadow: 0 15px 35px rgba(0,0,0,0.25);
  }

  .room-image {
    width: 100%;
    border-radius: 12px;
    margin-bottom: 15px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
    transition: transform 0.2s;

    &:hover {
      transform: translateY(-3px);
    }
  }

  h4 {
    margin: 10px 0 5px;
    font-size: 20px;
    color: #333;
    font-weight: 600;
  }

  p {
    font-size: 16px;
    color: #555;
    margin: 5px 0 10px;
  }

  .report-section {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 10px;

    button {
      background: #ff5a5f;
      color: #fff;
      border: none;
      border-radius: 6px;
      padding: 8px 12px;
      cursor: pointer;
      font-weight: bold;
      transition: background 0.2s, transform 0.2s;

      &:hover {
        background: #ff7b81;
        transform: scale(1.05);
      }
    }

    span {
      font-size: 14px;
      color: #777;
    }
  }
}
</style>


