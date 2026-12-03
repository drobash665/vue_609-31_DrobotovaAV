<script setup>
import { useFavoritesStore } from "@/stores/favorites";
import { useCartStore } from "@/stores/cart";

const favoritesStore = useFavoritesStore();
const cartStore = useCartStore();

defineProps({
  product: Object,
});
</script>
<template>
  <div
    class="p-5 bg-slate-100 rounded-xl flex flex-col justify-between gap-2"
  >
    <div>
      <img
        :src="product.imageUrl"
        alt=""
        class="mb-4"
      />
      <h3 class="text-xl font-semibold">
        {{ product.title }}
      </h3>
    </div>
    <div class="flex items-center justify-between gap-2">
      <div>
        <p class="text-slate-500">Цена</p>
        <b class="text-xl"
          >{{ product.price.toLocaleString("ru-RU") }} ₽</b
        >
      </div>
      <div class="flex items-center gap-3">
        <button
          @click="favoritesStore.toggleFavorite(product)"
          class="rounded-4xl shadow p-3 cursor-pointer hover:scale-110 transition"
          :class="[
            favoritesStore.isFavorite(product.id)
              ? 'bg-red-500'
              : 'bg-white',
          ]"
        >
          <!-- иконка like-outline.svg -->
          <svg
            width="20"
            height="20"
            viewBox="0 0 20 20"
            fill="none"
            xmlns="http://w3.org"
          >
            <path
              d="M9.99999 18.0417C9.74166 18.0417 9.49166 18.0083 9.28332 17.9333C6.09999 16.8417 1.04166 12.9667 1.04166 7.58332C1.04166 4.95832 3.14166 2.83332 5.73332 2.83332C7.23332 2.83332 8.64999 3.54166 9.99999 4.85832C11.35 3.54166 12.7667 2.83332 14.2667 2.83332C16.8583 2.83332 18.9583 4.95832 18.9583 7.58332C18.9583 12.9667 13.9 16.8417 10.7167 17.9333C10.5083 18.0083 10.2583 18.0417 9.99999 18.0417Z"
              :fill="
                favoritesStore.isFavorite(product.id)
                  ? '#fff'
                  : '#263141'
              "
            />
          </svg>
        </button>
        <button
          @click="
            cartStore.isAdded(product.id)
              ? cartStore.removeFromCart(product.id)
              : cartStore.addToCart(product)
          "
          class="rounded-4xl shadow p-3 cursor-pointer hover:scale-110 transition"
          :class="[
            cartStore.isAdded(product.id)
              ? 'bg-red-500'
              : 'bg-white',
          ]"
        >
          <svg
            width="20"
            height="20"
            viewBox="0 0 20 20"
            fill="none"
            xmlns="http://w3.org"
          >
            <!-- path иконки trash-icon.svg -->
            <path
              v-show="cartStore.isAdded(product.id)"
              d="M18 5.31667C15.225 5.04167 12.4333 4.9 9.65 4.9C8 4.9 6.35 4.98333 4.7 5.15L3 5.31667M7.58333 4.475L7.76666 3.38333C7.89999 2.59167 7.99999 2 9.40832 2H10.5917C12 2 12.1083 2.61667 12.2333 3.39167L12.4167 4.475M15.7083 7.61667L15.1667 16.0083C15.075 17.3167 15 18.3333 12.675 18.3333H7.325C5 18.3333 4.925 17.3167 4.83333 16.0083L4.29166 7.61667"
              stroke="white"
              stroke-width="1.25"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
            <!-- path иконки cart-icon.svg -->
            <path
              v-show="!cartStore.isAdded(product.id)"
              d="M4.16666 5.83333H15.6583C15.8912 5.83334 16.1214 5.88214 16.3343 5.97659C16.5471 6.07183 16.7378 6.20756 16.8936 6.37543C17.0494 6.5433 17.1669 6.73969 17.2388 6.95222C17.3108 7.16474 17.3356 7.38877 17.3117 7.61043L16.8117 12.6104C16.7706 13.0216 16.5782 13.4029 16.2717 13.6802C15.9652 13.9574 15.5667 14.1113 15.1533 14.1113H7.20833C6.82289 14.1113 6.44932 13.9777 6.1512 13.7328C5.85308 13.488 5.64888 13.1472 5.57333 12.7691L4.16666 5.83333Z"
              stroke="#263141"
              stroke-width="1.25"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
            <path
              v-show="!cartStore.isAdded(product.id)"
              d="M4.16666 5.83333L3.49166 3.13083C3.44652 2.95062 3.34246 2.79067 3.19512 2.67639C3.04778 2.56208 2.86513 2.49981 2.67916 2.49999H1.66666M6.66666 17.5H8.33332M13.3333 17.5H15"
              stroke="#263141"
              stroke-width="1.25"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </button>
      </div>
    </div>
  </div>
</template>
