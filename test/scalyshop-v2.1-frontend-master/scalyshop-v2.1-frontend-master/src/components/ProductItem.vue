<template>
  <b-list-group-item>
    <img alt="Product" src="../assets/game.png">
    {{ product.name }} - ( {{ product.price }}kr )
    <b-button type="button" variant="link" @click="$emit('order-product', product._id)">
      <img alt="Add To Cart" src="../assets/addtocart.jpg">
    </b-button>
    <p class="description">
      {{ product.description }}
    </p>
  </b-list-group-item>
</template>

<script>

export default {
  name: 'product-item',
  props: ['product']
}
</script>

<style scoped>
img {
  width: 33px;
  margin-right: 10px;
}

.description {
  font-size: 0.8em;
  color: #666;
  margin-top: 5px;
  margin-left: 45px; /* Align with text, offset by image width */
}
</style>
