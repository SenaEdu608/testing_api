# Testing API 

**Aprendiz:** John Jairo Zamudio Agudelo  
**Ficha:** 2977467  
**Evidencia:** API del Proyecto GA7-220501096-AA5-EV04

---

## Endpoints de la API

### 1. Registro de Usuario
- **Método:** POST  
- **URL:** `http://localhost/Decodificacion_proyecto_php/php/register.php`
- **Parámetros:**
  - `name`
  - `email`
  - `password`
  - `confirmedPassword`
- **Respuestas esperadas:**
  - 200 OK – Registro exitoso
  - 409 – Usuario ya registrado
  - 400 – Datos inválidos

---

### 2. Login de Usuario
- **Método:** POST  
- **URL:** `http://localhost/Decodificacion_proyecto_php/php/login.php`
- **Parámetros:**
  - `email`
  - `password`
- **Respuestas esperadas:**
  - 200 OK – Login exitoso
  - 401 – Credenciales incorrectas
  - 400 – Datos faltantes

---

### 3. Dashboard
- **Método:** GET  
- **URL:** `http://localhost/Decodificacion_proyecto_php/php/dashboard.php`
- **Requiere sesión activa**  
- Muestra el nombre del usuario en caso de éxito

---

## Pruebas Realizadas

> Las pruebas fueron realizadas con Postman. Las capturas de pantalla están en la carpeta `imagenes_zajuna/`. El video de pruebas está incluido por separado.

### 1. Registro de usuario exitoso
- **Datos usados:**   name: Viruz Agudelo, email: viruzagudelo@mail.com,
- **Resultado esperado:** 200 OK – Usuario registrado

### 2. Registro con email duplicado
- **Resultado esperado:** 409 – Email ya registrado

### 3. Login correcto
- **Resultado esperado:** 200 OK – Sesión iniciada correctamente

### 4. Login con contraseña incorrecta
- **Resultado esperado:** 401 – Credenciales incorrectas

### 5. Acceso a dashboard sin sesión
- **Resultado esperado:** error de autenticación o redirección

### 6. Acceso a dashboard con sesión activa
- **Resultado esperado:** dashboard visible con datos del usuario

---

## Estructura de Entrega

```
JOHN_ZAMUDIO_AA5_EV02/
├── Decodificacion_proyecto_php/    # Código fuente
├── imagenes_zajuna/                # Capturas de pantalla
├── testing_api.mp4                 # Video de las pruebas
```

---

## Enlace al repositorio

[https://github.com/SenaEdu608/testing_api.git](https://github.com/SenaEdu608/testing_api.git)

