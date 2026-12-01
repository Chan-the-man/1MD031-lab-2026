<template>
  <div class="burger">
    <h3>{{ burger.name }}</h3>
    <img v-bind:src="burger.img" v-bind:alt="burger.name">
    <p>{{ burger.kCal }} kCal</p>

    <dl>
      <dt>Allergener</dt>
      <dd v-if="burger.gluten"><span class="allergen">gluten</span></dd>
      <dd v-if="burger.lactose"><span class="allergen">laktos</span></dd>
    </dl>

    <button v-on:click="removeBurger">-</button>
    {{ amountOrdered }}
    <button v-on:click="addBurger">+</button>
  </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function () {
    return {
      amountOrdered: 0
    }
  },
  methods: {
    addBurger: function () {
      this.amountOrdered += 1;
      this.$emit('orderedBurger', { name: this.burger.name, amount: this.amountOrdered });
    },
    removeBurger: function () {
      if (this.amountOrdered > 0) {
        this.amountOrdered -= 1;
      }
      this.$emit('orderedBurger', { name: this.burger.name, amount: this.amountOrdered });
    }
  }
}
</script>

<style scoped>
.burger { padding: 15px; margin: 10px; }
.burger img { width: 100%; }
.allergen { font-weight: bold; }
</style>