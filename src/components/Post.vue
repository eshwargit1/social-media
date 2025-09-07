<template>
  <div class="post">
    <div class="post-header">
      <img :src="post.user.profilePic" :alt="post.user.name" class="profile-pic">
      <span>{{ post.user.name }}</span>
    </div>
    <p class="post-content">{{ post.content }}</p>
    <img :src="post.image" :alt="Post image" class="post-image" v-if="post.image">
    <div class="post-actions">
      <button @click="likePost">Like</button>
      <button @click="showComments">Comment</button>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  post: {
    type: Object,
    required: true
  }
});

const likePost = () => {
  // Handle like logic here
  console.log('Liking post:', props.post.id);
};

const showComments = () => {
  // Handle comment logic here
  console.log('Showing comments for post:', props.post.id);
};
</script>

<style scoped>
.post {
  border: 1px solid #ccc;
  border-radius: 5px;
  margin-bottom: 20px;
  padding: 15px;
}

.post-header {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
}

.profile-pic {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  margin-right: 10px;
}

.post-content {
  margin-bottom: 10px;
}

.post-image {
  max-width: 100%;
  border-radius: 5px;
  margin-bottom: 10px;
}

.post-actions button {
  margin-right: 10px;
}
</style>
