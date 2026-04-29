<template>
  <div id="app">
    <h1>{{ $t("title") }}</h1>
    <p>{{ $t("description") }}</p>

    <button @click="changeLang('en')">EN</button>
    <button @click="changeLang('fr')">FR</button>
  </div>
</template>

<script>
export default {
  methods: {
    changeLang(lang) {
      this.$i18n.locale = lang;
    },
  },
};
</script>
