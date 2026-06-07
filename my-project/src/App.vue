<template>
  <div>
    <nav>
      <RouterLink to="/">Главная</RouterLink> |
      <RouterLink to="/about">О нас</RouterLink> |
      <RouterLink to="/contacts">Контакты</RouterLink> |
      <RouterLink to="/user/123">Профиль</RouterLink>
    </nav>
    <RouterView />
  </div>
</template>

<style>
nav {
  padding: 10px;
  background-color: #f0f0f0;
}
RouterLink {
  margin: 0 10px;
  text-decoration: none;
  color: blue;
}
RouterLink:hover {
  text-decoration: underline;
}
</style>