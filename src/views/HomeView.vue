<template>
  <div>
    <header id="top">
      <h1>Välkommen till BurgerOnline</h1>
      <img src="https://images.unsplash.com/photo-1597290282695-edc43d0e7129?w=900&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D" alt="Restaurang">
    </header>

    <main>
      <section id="burgers">
        <h2>Välj burgare</h2>
        <div class="wrapper">
          <Burger v-for="burger in burgers"
                  v-bind:burger="burger"
                  v-bind:key="burger.name"
                  v-on:orderedBurger="addToOrder($event)"/>
        </div>
      </section>

      <section id="customer-info">
        <h2>Kundinformation</h2>
        <h3>Leveransuppgifter</h3>
        <div>
          <p>
            <label for="fullname">Name</label><br>
            <input type="text" id="fullname" v-model="fullname" required placeholder="Full name">
          </p>
          <p>
            <label for="email">E-mail</label><br>
            <input type="email" id="email" v-model="email" required placeholder="E-mail address">
          </p>
          <section>
            <h2>Välj leveransplats</h2>
            <div id="mapContainer">
              <div id="map" v-on:click="setLocation">
                <div id="target" v-bind:style="{ left: location.x + 'px', top: location.y + 'px' }">T</div>
              </div>
            </div>
          </section>
        </div>
      </section>

      <section>
        <h2>Betalningsmetod</h2>
        <p>
          <label for="betalning">Betalning</label><br>
          <select id="betalning" v-model="payment">
            <option selected>Kort</option>
            <option>Swish</option>
            <option>Apple pay</option>
          </select>
        </p>
      </section>

      <section>
        <div>Ange kön</div>
        <input type="radio" id="man" v-model="gender" value="male">
        <label for="man">Man</label>
        <input type="radio" id="kvinna" v-model="gender" value="female">
        <label for="kvinna">Kvinna</label>
        <input type="radio" id="nej" v-model="gender" value="none">
        <label for="nej">Vill ej ange</label>
      </section>

      <section>
        <button type="submit" v-on:click="placeOrder">Place order</button>
      </section>
    </main>

    <hr>
    <footer>&copy; Burger inc</footer>
  </div>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");

function MenuItem(name, img, kCal, gluten, lactose) {
  this.name = name;
  this.img = img;
  this.kCal = kCal;
  this.gluten = gluten;
  this.lactose = lactose;
}

const burgers = [
  new MenuItem("Cheese burger", "https://www.hungryjacks.com.au/Upload/HJ/Media/Menu/product/Main/HJD0042_BBQ_Cheeseburger_ALC_WEB_800x600px_2.png", 600, true, true),
  new MenuItem("Chicken burger", "https://cdn-bk-se-ordering.azureedge.net/media/l2zl04kj/fo_1100x1024_gourmet-japanese-katsu-chicken.png", 500, true, false),
  new MenuItem("Big back burger", "https://cdn-bk-se-ordering.azureedge.net/media/4qol044m/fo_1100x1024_whopper.png", 900, true, true)
]

console.log(burgers);

export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: menu,
      fullname: "",
      email: "",
      payment: "Kort",
      gender: "",
      orderedBurgers: {},
      location: { x: 0, y: 0 }
    }
  },

methods: {
  placeOrder: function () {
    socket.emit("addOrder", {
      orderId: this.getOrderNumber(),
      details: { x: this.location.x, y: this.location.y },
      orderItems: this.orderedBurgers,
      customer: { name: this.fullname, email: this.email,
                  payment: this.payment, gender: this.gender }
    });
  },
  addToOrder: function (event) {
    this.orderedBurgers[event.name] = event.amount;
  },
  getOrderNumber: function () {
    return Math.floor(Math.random() * 100000);
  },
  setLocation: function (event) {
    const offset = { x: event.currentTarget.getBoundingClientRect().left,
                     y: event.currentTarget.getBoundingClientRect().top };
    this.location = { x: event.clientX - 10 - offset.x,
                      y: event.clientY - 10 - offset.y };
  }
}
}
</script>

<style>

  @import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');

#mapContainer {
  width: 100%;
  height: 400px;
  overflow: scroll;
}
#map {
  background: url("/img/polacks.jpg");
  width: 1920px;
  height: 1078px;
  position: relative;
}
#target {
  position: absolute;
  font-weight: bold;
  color: red;
}

body {
    font-size: 12pt;
    font-family: "Poppins", arial, sans-serif;
}

p {
    color: red;
}

h1 {
    font-family: 'Agbalumo';
    font-size: 36pt;
}
main, header, footer, nav ul {
    max-width: 40rem;
    margin: 0 auto 0 auto;
}
main {
    background-color: bisque;
}


.allergen {
    font-weight: bold;
}
    
#burgers {
    background-color: black;
    color:white
}

button:hover {
    background-color:black ;
    cursor: pointer;

}

section {
    margin: 2px;
    border: 2px dashed currentColor;
    padding: 20px;
}

button {
    margin-top: 30px;
}

.burger {
    padding: 15px;
    margin: 10px;
}

.burger img {
    width: 100%;
}

#top {
    
    height: 250px;
    overflow: hidden;
    position: relative;
}

#top img {
    opacity: 0.5;
    height: auto;
    width: 100%;
}

#top h1 {
    position:absolute;
    top: 0;
    left: 0;
    padding: 40px;
    z-index: 1;
}

.wrapper {
    display: grid;
    grid-template-columns: 33% 33% 33%;
}
</style>