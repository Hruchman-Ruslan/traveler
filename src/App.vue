<script setup lang="ts">
import IButton from '@/components/IButton/IButton.vue'
</script>

<template>
  <main class="container">
    <section class="content">
      <div class="box">
        <img src="./assets/img/map-pin.svg" alt="logo" width="100" height="100" />
        <h1>IT traveler</h1>
        <p>
          A simple and user-friendly web application that lets you mark your favorite places as well
          as those you’d love to visit. Don’t wait—give it a try yourself!
        </p>
        <IButton />
      </div>

      <div class="nav">
        <p>Don't have an account yet?</p>
        <a href="#">Register</a>
        <span>or</span>
        <a href="#">Login</a>
      </div>
    </section>

    <section class="map">
      <img src="./assets/img/static-map.png" alt="googl map" />
    </section>
  </main>
</template>

<style lang="scss" scoped>
%white-text {
  color: white;
  letter-spacing: -0.41px;
}

%text-base {
  @extend %white-text;
  font-size: 18px;
  font-weight: 400;
  line-height: 24px;
}

%text-small {
  @extend %white-text;
  font-size: 14px;
  line-height: 20px;
}

.container {
  display: flex;
}

.content {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  flex: 1;

  padding: 250px 10px 40px 10px;
  background-color: #f3743d;

  .box {
    max-width: 500px;
    padding-inline: 10px;
    text-align: center;

    img {
      margin: auto;
      margin-bottom: 24px;
    }

    h1 {
      @extend %white-text;
      margin-bottom: 28px;
      font-size: 38px;
      font-weight: 700;
    }

    p {
      @extend %text-base;
      margin-bottom: 44px;
    }
  }

  .nav {
    display: flex;
    align-items: center;
    gap: 4px;

    p {
      @extend %text-small;
      margin-bottom: 0;
    }

    a,
    span {
      @extend %text-small;
      text-decoration: underline;
    }
  }
}

.map {
  flex: 1;
  height: 100vh;

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }
}
</style>
