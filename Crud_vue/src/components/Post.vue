<script setup>
import { RouterLink } from 'vue-router';
import axios from 'axios';

const props = defineProps({
  post: Object
});

const emit = defineEmits(['deleted']);

const deletePost = async (id) => {
  try {
    const confirmar = window.confirm('¿Estás seguro de que deseas eliminar esta publicación?');
    if (confirmar) {
        await axios.delete(`http://localhost:8080/posts/${id}`);
        // avisa al padre para que recargue la lista
        emit('deleted', id);
    }
  } catch (error) {
    console.error('Error al eliminar la publicación:', error);
  }
};
</script>

<template>    
  <tr>        
    <td>{{ post.id }}</td>        
    <td>{{ post.title }}</td>        
    <td>            
      <RouterLink :to="`/posts/${post.id}`" class="btn btn-green">O</RouterLink>
      <RouterLink :to="`/posts/${post.id}/edit`" class="btn btn-blue">/</RouterLink>
      <button @click="deletePost(post.id)" class="btn btn-red">X</button>        
    </td>    
  </tr>
</template>