
# Guía: Crear un bot que consulte y ejecute APIs con Copilot Studio y Zendesk

## Objetivo

Configurar un bot en Copilot Studio que interprete solicitudes en lenguaje natural y ejecute operaciones sobre una API para consultar y gestionar tickets de Zendesk.

El formato de respuesta preferido es JSON.

**Importante:** Para ejecutar las APIs, es necesario configurar acciones en Copilot Studio mediante Power Automate, conectores o una API personalizada.

---

## 1. Consultar todos los tickets de un usuario (GET)

**Prompt para el bot:**

Quiero consultar todos los tickets asociados al usuario con ID 6. Devuélveme todos los registros con su identificador, fecha, importe, producto y rutas de los archivos adjuntos. Presenta los resultados en formato JSON.

**Comportamiento esperado:**
- Recibir el ID del usuario.
- Consultar la API.
- Recuperar todos los tickets asociados.
- Mostrar todos los registros completos.
- Devolver los resultados en JSON.

---

## 2. Consultar un ticket concreto (GET)

**Prompt para el bot:**

Quiero obtener toda la información del ticket con ID 1254. Consulta sus datos mediante la API y devuélveme el resultado en JSON, incluyendo fecha, importe, producto, nombre del archivo y rutas de almacenamiento.

**Comportamiento esperado:**
- Recibir el ID del ticket.
- Consultar el registro.
- Recuperar todos los campos disponibles.
- Indicar los campos sin información.

---

## 3. Crear un registro nuevo (POST)

**Prompt para el bot:**

Quiero crear un registro nuevo mediante la API. Solicítame los siguientes datos: fecha, importe, producto, fileName, azureStoragePath y sharePointPath. Cuando tenga todos los datos, envíalos mediante una petición POST y confirma si el registro se ha creado correctamente.

**JSON esperado:**

```json
{
  "fecha": "2026-12-02T17:39:36.691Z",
  "importe": "150",
  "producto": "Producto A",
  "fileName": "factura.pdf",
  "azureStoragePath": "/tickets/factura.pdf",
  "sharePointPath": "/documentos/factura.pdf"
}
```

**Comportamiento esperado:**
- Solicitar los campos necesarios.
- Validar los datos.
- Construir el JSON.
- Ejecutar POST.
- Devolver la respuesta del servidor.

---

## 4. Actualizar un ticket (PUT)

**Prompt para el bot:**

Quiero actualizar el ticket con ID 1254. Permíteme modificar el importe y el producto. Envía los cambios mediante una petición PUT a la API y muéstrame la respuesta del servidor.

**Comportamiento esperado:**
- Recibir el ID del ticket.
- Recibir los campos que se modificarán.
- Comprobar que el registro existe.
- Ejecutar PUT.
- Devolver el resultado.

---

## 5. Eliminar un ticket (DELETE)

**Prompt para el bot:**

Quiero eliminar el ticket con ID 1254. Primero comprueba que existe. Antes de eliminarlo, solicita mi confirmación. Si confirmo, ejecuta la petición DELETE y devuelve el resultado.

**Comportamiento esperado:**
- Comprobar que existe el ticket.
- Solicitar confirmación.
- Ejecutar DELETE únicamente después de confirmar.
- Informar del resultado.

---

## 6. Resumen de operaciones HTTP

| Operación | Método HTTP | Función |
|---|---|---|
| Consultar tickets | GET | Recuperar registros |
| Consultar un ticket | GET | Obtener un registro |
| Crear registro | POST | Insertar información |
| Actualizar registro | PUT | Modificar información |
| Eliminar registro | DELETE | Borrar información |

---

## 7. Arquitectura general

1. **Usuario:** formula una pregunta al bot.
2. **Copilot Studio:** identifica la intención y obtiene los parámetros.
3. **Flujo o acción:** ejecuta la operación correspondiente.
4. **API / Zendesk:** consulta o modifica los registros.
5. **Respuesta del bot:** devuelve los resultados en JSON.

---

## 8. Recomendaciones de configuración

- Crear una acción o flujo para cada operación.
- Definir los parámetros de entrada y salida.
- Validar los datos antes de llamar a la API.
- Devolver todos los registros cuando se soliciten detalles.
- No inventar información.
- Gestionar errores de autenticación y permisos.
- No mostrar contraseñas ni tokens.
- Solicitar confirmación antes de eliminar registros.

---

## 9. Ejemplos adicionales de preguntas

**Consultar tickets:**
Busca todos los tickets del usuario 6 y devuelve los registros completos en JSON.

**Consultar un ticket:**
Muéstrame toda la información del ticket 1254 en formato JSON.

**Crear un registro:**
Quiero crear un registro nuevo. Solicítame los datos necesarios y envíalos mediante POST.

**Actualizar un registro:**
Actualiza el importe del ticket 1254 a 175.

**Eliminar un registro:**
Comprueba si existe el ticket 1254 y dime si se puede eliminar. No lo elimines todavía.

---

## 10. Consideraciones finales

Los ejemplos describen el comportamiento deseado del bot. Los endpoints, métodos HTTP, esquemas JSON, autenticación y permisos deben configurarse según la API real conectada a Copilot Studio.
