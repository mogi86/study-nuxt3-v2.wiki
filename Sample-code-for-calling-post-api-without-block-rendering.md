https://github.com/mogi86/study-nuxt3-v2/blob/v0.0.8/src/pages/fetch.vue

It seems that I can call post api without blocking rendering by using `useLazyFetch` in `<script setup>` or `$fetch` in `onMounted()`.