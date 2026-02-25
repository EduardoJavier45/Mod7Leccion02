# Documentación del Proyecto: Consumo de API con Vue.js y Axios

## 1. Cómo se realizó la petición a la API con Axios

La petición a la API se realizó utilizando **Axios**, una biblioteca de JavaScript para realizar solicitudes HTTP. El proceso se implementó en el componente `ApiExample.vue` de la siguiente manera:

### Instalación de Axios
Primero, se instaló Axios en el proyecto mediante el comando:
```bash
npm install axios
```

### Importación y uso
En el componente, se importó Axios al inicio del bloque `<script>`:
```javascript
import axios from 'axios';
```

### Implementación de la petición
La solicitud se realizó dentro de un método asíncrono llamado `fetchUsers()`, que se ejecuta automáticamente cuando el componente se monta en el DOM (hook `mounted()`):

```javascript
async fetchUsers() {
  this.loading = true;
  this.error = null;
  
  try {
    const response = await axios.get('https://reqres.in/api/users?page=1', {
      headers: {
        'x-api-key': 'reqres-free-v1'
      }
    });
    
    this.users = response.data.data;
    console.log('Datos obtenidos exitosamente:', this.users);
    
  } catch (error) {
    this.error = error.message || 'Error desconocido';
    console.error('Error al consumir la API:', error);
  } finally {
    this.loading = false;
  }
}
```

**Características principales:**
- Se utilizó `await axios.get()` para realizar una solicitud GET asíncrona
- La URL de la API es: `https://reqres.in/api/users?page=1`
- Los datos obtenidos se almacenan en la variable reactiva `users`
- Se implementó un sistema de estados (loading, error) para mejorar la experiencia del usuario

---

## 2. Cómo se usó la clave API (x-api-key) en la solicitud

La clave API se incluyó mediante el parámetro `headers` en la configuración de la solicitud de Axios:

```javascript
const response = await axios.get('https://reqres.in/api/users?page=1', {
  headers: {
    'x-api-key': 'reqres-free-v1'
  }
});
```

### Explicación:
- **headers**: Es un objeto que contiene los encabezados HTTP personalizados
- **'x-api-key'**: Es el nombre del encabezado que la API espera recibir
- **'reqres-free-v1'**: Es el valor de la clave API proporcionada por el servicio ReqRes

Este encabezado se envía automáticamente con cada solicitud HTTP realizada a través de Axios, permitiendo que el servidor identifique y autentique la petición.

### Ventajas de usar headers personalizados:
1. **Seguridad**: Permite identificar y autorizar solicitudes legítimas
2. **Rate limiting**: El servidor puede controlar el número de peticiones por clave
3. **Monitoreo**: Facilita el seguimiento del uso de la API
4. **Versioning**: Diferentes claves pueden acceder a diferentes versiones de la API

---

## 3. Qué ocurre si no se incluye la clave API

Si no se incluye la clave API (header `x-api-key`) en la solicitud, pueden ocurrir varios escenarios dependiendo de la configuración del servidor:

### Escenarios posibles:

#### A) Error de autenticación (HTTP 401):
```
Error: Request failed with status code 401
Mensaje: "Unauthorized - API key is required"
```
El servidor rechaza la petición porque no puede verificar la autenticidad del cliente.

#### B) Error de acceso prohibido (HTTP 403):
```
Error: Request failed with status code 403
Mensaje: "Forbidden - Invalid or missing API key"
```
El servidor identifica la falta de credenciales y niega el acceso.

#### C) La API puede responder con datos limitados:
Algunas APIs públicas permiten acceso sin clave pero con restricciones:
- Límite de peticiones más bajo
- Datos incompletos o limitados
- Funcionalidad reducida

### En nuestro caso específico (ReqRes):
La API de ReqRes es principalmente una API de prueba, por lo que:
- **Podría funcionar sin el header**: Aunque se solicita el header, la API puede responder igualmente
- **Buenas prácticas**: Es importante incluirlo para simular un escenario real de producción
- **Preparación**: Nos prepara para trabajar con APIs que sí requieren autenticación estricta

### Consecuencias de no incluir la clave:
1. ❌ Solicitudes rechazadas o bloqueadas
2. ❌ Imposibilidad de acceder a recursos protegidos
3. ❌ Errores en la aplicación que afectan la experiencia del usuario
4. ❌ Dificultad para depurar problemas de autenticación

---

## 4. Cómo se manejaron errores con try...catch

El manejo de errores se implementó utilizando la estructura `try...catch...finally`, que es fundamental para crear aplicaciones robustas y prevenir fallos inesperados.

### Estructura implementada:

```javascript
async fetchUsers() {
  this.loading = true;
  this.error = null;
  
  try {
    // Código que puede generar errores
    const response = await axios.get('https://reqres.in/api/users?page=1', {
      headers: {
        'x-api-key': 'reqres-free-v1'
      }
    });
    
    this.users = response.data.data;
    console.log('Datos obtenidos exitosamente:', this.users);
    
  } catch (error) {
    // Manejo de errores
    this.error = error.message || 'Error desconocido';
    console.error('Error al consumir la API:', error);
    
  } finally {
    // Código que se ejecuta siempre
    this.loading = false;
  }
}
```

### Explicación de cada bloque:

#### **try { }**
- Contiene el código que puede generar errores
- Se ejecuta normalmente si no hay problemas
- Si ocurre un error, detiene la ejecución y pasa al bloque `catch`

#### **catch (error) { }**
- Captura cualquier error que ocurra en el bloque `try`
- Recibe el objeto `error` con información del problema
- Permite manejar el error de forma controlada:
  - Mostrar mensajes al usuario
  - Registrar el error en consola
  - Prevenir que la aplicación se rompa

#### **finally { }**
- Se ejecuta **siempre**, haya error o no
- Ideal para tareas de limpieza:
  - Ocultar indicadores de carga
  - Cerrar conexiones
  - Restablecer estados

### Tipos de errores capturados:

1. **Errores de red**:
   ```
   Error: Network Error
   - Sin conexión a Internet
   - Servidor no disponible
   ```

2. **Errores HTTP**:
   ```
   Error: Request failed with status code 404
   - URL incorrecta
   - Recurso no encontrado
   ```

3. **Errores de timeout**:
   ```
   Error: timeout of 10000ms exceeded
   - La petición tardó demasiado
   ```

4. **Errores de sintaxis/parseo**:
   ```
   Error: Unexpected token in JSON
   - Respuesta malformada del servidor
   ```

### Beneficios del manejo de errores:

✅ **Experiencia del usuario mejorada**: El usuario ve mensajes claros en lugar de una pantalla en blanco

✅ **Debugging facilitado**: Los errores se registran en consola para depuración

✅ **Aplicación estable**: Previene que errores individuales rompan toda la aplicación

✅ **Feedback visual**: Se muestran estados de carga y error en la interfaz

### Implementación en el template:

El manejo de errores también se refleja en el template con renderizado condicional:

```vue
<template>
  <div class="api-example">
    <h2>Lista de Usuarios desde API</h2>
    
    <!-- Estado de carga -->
    <div v-if="loading" class="loading">
      Cargando datos...
    </div>
    
    <!-- Estado de error -->
    <div v-else-if="error" class="error">
      <p>Error al cargar datos: {{ error }}</p>
    </div>
    
    <!-- Estado exitoso -->
    <div v-else class="users-list">
      <!-- Lista de usuarios -->
    </div>
  </div>
</template>
```

---

## Conclusión

Este proyecto demuestra las **mejores prácticas** para consumir APIs en aplicaciones Vue.js:

1. ✅ Uso de Axios para peticiones HTTP
2. ✅ Configuración de headers personalizados para autenticación
3. ✅ Manejo robusto de errores con try...catch
4. ✅ Implementación del ciclo de vida con el hook `mounted()`
5. ✅ Estados reactivos para loading y errores
6. ✅ Feedback visual para el usuario

El resultado es una aplicación **confiable, mantenible y con buena experiencia de usuario**.

---

## Tecnologías utilizadas

- **Vue.js 3**: Framework progresivo de JavaScript
- **Axios**: Cliente HTTP basado en promesas
- **ReqRes API**: API de prueba para desarrollo
- **Vue CLI**: Herramienta de scaffolding para proyectos Vue

---

**Desarrollado por:** [Tu Nombre]  
**Fecha:** 25 de febrero de 2026  
**Proyecto:** api-practica
