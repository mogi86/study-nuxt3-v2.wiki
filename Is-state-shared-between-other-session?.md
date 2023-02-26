According to document ( https://nuxt.com/docs/getting-started/state-management#best-practices ),
`ref()` that defined outside of `<script setup>` is shared other session.
So, I confirmed by preparing "state2" that defined outside of `<script setup>`.
However, there is no shared state.

- Code to confirm
[src/pages/state.vue](https://github.com/mogi86/study-nuxt3-v2/blob/7bace9c03cb6d2ccb5ba3aa90a5b1d5e7b80c30b/src/pages/state.vue)