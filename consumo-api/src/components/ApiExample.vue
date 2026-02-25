<template>
  <div class="api-example">
    <h2>Lista de Usuarios desde API</h2>
    
    <div v-if="loading" class="loading">
      Cargando datos...
    </div>
    
    <div v-else-if="error" class="error">
      <p>Error al cargar datos: {{ error }}</p>
    </div>
    
    <div v-else class="users-list">
      <div v-for="user in users" :key="user.id" class="user-card">
        <img :src="user.avatar" :alt="user.first_name" class="avatar">
        <div class="user-info">
          <h3>{{ user.first_name }} {{ user.last_name }}</h3>
          <p class="email">{{ user.email }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'ApiExample',
  data() {
    return {
      users: [],
      loading: false,
      error: null
    };
  },
  mounted() {
    // El hook mounted se ejecuta cuando el componente se monta en el DOM
    this.fetchUsers();
  },
  methods: {
    async fetchUsers() {
      this.loading = true;
      this.error = null;
      
      try {
        // Realizar solicitud GET a la API con el header requerido
        const response = await axios.get('https://reqres.in/api/users?page=1', {
          headers: {
            'x-api-key': 'reqres-free-v1'
          }
        });
        
        // Almacenar los usuarios en la variable del componente
        this.users = response.data.data;
        console.log('Datos obtenidos exitosamente:', this.users);
        
      } catch (error) {
        // Capturar y manejar errores
        this.error = error.message || 'Error desconocido';
        console.error('Error al consumir la API:', error);
      } finally {
        this.loading = false;
      }
    }
  }
};
</script>

<style scoped>
.api-example {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

h2 {
  color: #42b983;
  text-align: center;
  margin-bottom: 30px;
}

.loading {
  text-align: center;
  font-size: 18px;
  color: #666;
  padding: 40px;
}

.error {
  background-color: #fee;
  border: 1px solid #fcc;
  color: #c33;
  padding: 15px;
  border-radius: 5px;
  text-align: center;
}

.users-list {
  display: grid;
  gap: 20px;
}

.user-card {
  display: flex;
  align-items: center;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #f9f9f9;
  transition: transform 0.2s, box-shadow 0.2s;
}

.user-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  margin-right: 20px;
  border: 3px solid #42b983;
}

.user-info {
  flex: 1;
}

.user-info h3 {
  margin: 0 0 8px 0;
  color: #333;
  font-size: 20px;
}

.email {
  margin: 0;
  color: #666;
  font-size: 16px;
}
</style>
