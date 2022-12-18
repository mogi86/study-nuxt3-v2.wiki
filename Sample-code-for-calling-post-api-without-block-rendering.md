https://github.com/mogi86/study-nuxt3-v2/blob/v0.0.9/src/pages/fetch_lazy_fetch_call_post_api.vue

It seems that I can call post api without blocking rendering by using `useLazyFetch` in `<script setup>` or `$fetch` in `onMounted()`.