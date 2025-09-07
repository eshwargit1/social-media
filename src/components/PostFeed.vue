<template>
  <div class="post-feed">
    <Post v-for="post in posts" :key="post.id" :post="post" />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import Post from './Post.vue';
import { posts as mockPosts } from '../mock/posts.js';

const posts = ref([]);

onMounted(() => {
  // In a real application, you would fetch this data from an API
  posts.value = mockPosts;
});
</script>

<style scoped>
.post-feed {
  max-width: 600px;
  margin: 0 auto;
}
</style>
