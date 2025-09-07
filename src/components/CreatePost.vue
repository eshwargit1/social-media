<template>
  <div class="create-post-container">
    <h3>Create a new post</h3>
    <form @submit.prevent="submitPost">
      <textarea v-model="content" placeholder="What's on your mind?"></textarea>
      <input type="file" @change="handleFileUpload">
      <button type="submit">Post</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const content = ref('');
const image = ref(null);

const handleFileUpload = (event) => {
  image.value = event.target.files[0];
};

const submitPost = () => {
  // In a real app, you'd emit an event to the parent component or use a state management solution
  console.log('New post:', content.value, image.value);
  // Reset form
  content.value = '';
  image.value = null;
};
</script>

<style scoped>
.create-post-container {
  margin-bottom: 20px;
}

textarea {
  width: 100%;
  height: 100px;
  margin-bottom: 10px;
}

input[type="file"] {
  margin-bottom: 10px;
}
</style>
