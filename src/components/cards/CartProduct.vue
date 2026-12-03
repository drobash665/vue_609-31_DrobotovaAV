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
    class="p-5 bg-slate-100 rounded-4xl flex items-start justify-between gap-10"
  >
    <div class="flex gap-4 flex-1">
      <div class="w-30 h-30 overflow-hidden">
        <img
          :src="product.imageUrl"
          alt=""
          class="w-full h-full object-cover"
        />
      </div>
      <div class="pt-2">
        <h3 class="text-xl font-semibold mb-3">
          {{ product.title }}
        </h3>
        <div class="flex gap-3 items-center">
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
              xmlns="http://www.w3.org/2000/svg"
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
            @click="cartStore.removeFromCart(product.id)"
            class="rounded-4xl bg-white shadow p-3 cursor-pointer hover:scale-110 transition"
          >
            <!-- Иконка trash-icon -->
            <svg
              width="20"
              height="20"
              viewBox="0 0 20 20"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M18 5.31667C15.225 5.04167 12.4333 4.9 9.65 4.9C8 4.9 6.35 4.98333 4.7 5.15L3 5.31667M7.58333 4.475L7.76666 3.38333C7.89999 2.59167 7.99999 2 9.40832 2H10.5917C12 2 12.1083 2.61667 12.2333 3.39167L12.4167 4.475M15.7083 7.61667L15.1667 16.0083C15.075 17.3167 15 18.3333 12.675 18.3333H7.325C5 18.3333 4.925 17.3167 4.83333 16.0083L4.29166 7.61667M8.60832 13.75H11.3833M7.91666 10.4167H12.0833"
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
    <div class="pt-2">
      <b class="text-xl">{{ product.price.toLocaleString("ru-RU") }} ₽</b>
    </div>
    <div class="rounded-4xl bg-white p-1 flex items-center">
      <button
        class="cursor-pointer w-10 h-10 font-bold flex items-center justify-center rounded-4xl p-1 hover:bg-slate-200 transition"
        @click="cartStore.updateQuantity(product.id, -1)"
      >
        -
      </button>
      <span class="w-12 text-center">{{ product.quantity }}</span>
      <button
        class="cursor-pointer w-10 h-10 font-bold flex items-center justify-center rounded-4xl p-1 hover:bg-slate-200 transition"
        @click="cartStore.updateQuantity(product.id, 1)"
      >
        +
      </button>
    </div>
  </div>
</template>
