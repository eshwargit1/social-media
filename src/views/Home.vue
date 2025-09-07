npm run dev
<template>
  <div class="home-container">
    <h2>Home</h2>
    <p>Welcome to your social media feed!</p>
    <CreatePost />
    <PostFeed />
  </div>
</template>

<script setup>
import CreatePost from '../components/CreatePost.vue';
import PostFeed from '../components/PostFeed.vue';
</script>

<style scoped>
.home-container {
  max-width: 800px;
  margin: 20px auto;
  padding: 20px;
}
</style>
