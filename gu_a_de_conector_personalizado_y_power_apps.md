# Guía completa: Conector Personalizado con `X-Token`, Políticas y Power Apps

Este documento recopila paso a paso toda la configuración realizada para el conector personalizado (**Tickets Connector / CONECTORPRACTICAEXAMEN**) y su integración en **Power Apps**.

---

## 1. Definición de acciones en el Conector Personalizado (`3. Definition`)

### A. Acción protegida con `X-Token` (ejemplo: `CreateTicket` / `PostTicket` y `GetTickets`)
Para configurar una acción que requiere el encabezado personalizado `X-Token`:

1. En la pestaña **3. Definition**, ve a la sección **Request** y haz clic en **+ Import from sample**.
2. Completa los campos:
   * **Verb:** `POST` (para crear) o `GET` (para listar).
   * **URL:** `https://apiejemplos2026a.azurewebsites.net/Tickets/CreateTicket` (o la ruta correspondiente).
   * **Headers:**
     ```text
     X-Token: ejemplo-token
     Content-Type: application/json
     ```
   * **Body** *(solo en `POST`)*: pega el JSON de ejemplo con los campos esperados (`fecha`, `importe`, `producto`, `fileName`, `azureStoragePath`, `sharePointPath`).
3. Haz clic en **Import** y verifica que en **Request** aparezcan:
   * `X-Token` y `Content-Type` bajo **Headers**.
   * `body` bajo **Body**.

> **Consejo práctico:** Si no quieres tener que escribir `'Content-Type': "application/json"` en cada llamada desde Power Apps, puedes definirlo con valor fijo/por defecto en la definición del parámetro o mediante una política.

---

### B. Acción pública sin token: `Login`
El endpoint de inicio de sesión (`POST https://apiejemplos2026a.azurewebsites.net/api/AuthTickets/Login` o `/api/Auth/Login`) **no lleva `X-Token`**. Si se incluye o se le aplica una política de cabecera errónea, devolverá error `401 Unauthorized`.

1. En **3. Definition**, crea o selecciona la acción de **Login**.
2. En **+ Import from sample**, configura:
   * **Verb:** `POST`
   * **URL:** la ruta exacta de Swagger (por ejemplo, `https://apiejemplos2026a.azurewebsites.net/api/AuthTickets/Login`).
   * **Headers:**
     ```text
     Content-Type: application/json
     ```
   * **Body:**
     ```json
     {
       "userName": "iker.martin@tajamar365.com",
       "password": "12345"
     }
     ```
3. Importa la muestra y asegúrate de que **`X-Token` no figure** en los encabezados de esta acción.

---

## 2. Declaración y gestión de Políticas (`Policies`)

En el panel izquierdo de **3. Definition**, bajo **Policies**, puedes alterar el comportamiento de las peticiones antes de enviarlas a la API:

1. Haz clic en **+ New policy**.
2. Selecciona la plantilla **Set HTTP header** (`SetAuthHeader` / `SetAuth`).
3. Configura el nombre del encabezado como `X-Token` y establece su valor o expresión correspondiente.
4. **Importante sobre el alcance de las políticas:**
   * Verifica a qué operaciones se aplica la política.
   * Si tienes una política (`SetAuthHeader` / `SetAuth`) activa sobre la acción de **Login** enviando un token vacío o inválido, la API devolverá **`401`**. Asegúrate de que la política aplique solo a las acciones protegidas (como `CreateTicket` o `GetTickets`) o de que no interfiera con el login.
5. Pulsa siempre **Update connector** (arriba a la derecha) después de cualquier cambio antes de pasar a **5. Test**.

---

## 3. Pruebas en el Conector (`5. Test`) y solución de errores

### Solución al error `401 Unauthorized` (`rfc9110#section-15.5.2`)
* **En Login:** ocurre si la URL no coincide exactamente con Swagger, si `X-Token` se quedó definido en los headers de esa acción, o si una política está inyectando una cabecera de autorización incorrecta.
* **En GetTickets / CreateTicket:** ocurre si el campo `X-Token` va vacío o contiene comillas escapadas de más.

### Cómo interpretar la respuesta del `Login` (`Status 200`)
Al probar el **Login** correctamente, devuelve un código `200` y en el **Body** entrega el token de sesión JWT en formato texto serializado:
```text
"{\"alg\":\"HS256\",\"typ\":\"JWT\"}{\"UserData\":\"{\\\"IdUsuario\\\":6,\\\"Nombre\\\":\\\"IKER \\\"...}"
```
* Para probar manualmente **GetTickets** o **CreateTicket** en la pestaña **5. Test**, pega el token en el campo `X-Token` **sin las comillas exteriores** y con las comillas internas limpias (`"` en lugar de `\"`).

---

## 4. Integración y fórmulas en Power Apps

### A. Guardar el token al hacer Login (`Set`)
En la propiedad `OnSelect` del botón de iniciar sesión, almacena el resultado del login en una variable global (`varToken`):

```powerapps
Set(
    varToken;
    CONECTORPRACTICAEXAMEN.Login({
        userName: USERNAME.Text;
        password: PASSWORD.Text
    })
)
```

---

### B. Crear un ticket pasando el token (`PostTicket` / `CreateTicket`)
En el `OnSelect` del botón para registrar un ticket, pasa `varToken` dentro de `'X-Token'`:

```powerapps
CONECTORPRACTICAEXAMEN.PostTicket({
    'X-Token': varToken;
    fecha: FECHA.Text;
    importe: IMPORTE.Text;
    producto: PRODUCTO.Text;
    fileName: FILENAME.Text;
    azureStoragePath: AZUREPATH.Text;
    sharePointPath: SHAREPOINTPATH.Text
})
```

> **Nota si `varToken` conserva comillas extra:** si el conector devuelve la cadena con comillas envolventes y la API da `401`, límpiala al enviarla:
> ```powerapps
> 'X-Token': Substitute(Mid(varToken; 2; Len(varToken) - 2); "\"""; "\"")
> ```

---

### C. Obtener tickets y guardarlos en una colección (`ClearCollect`)
Para consultar los tickets y guardarlos en la colección `colTickets`:

```powerapps
ClearCollect(
    colTickets;
    CONECTORPRACTICAEXAMEN.GetTickets(
        "application/json";
        {'X-Token': varToken}
    )
)
```

* *(Nota: dado que `Login` devuelve directamente una cadena de texto con el token JWT y la API usa el encabezado `X-Token`, se pasa `varToken` directamente en lugar de `"Bearer " & varToken.response`).*

---

## 5. Checklist rápido de verificación

- [ ] **Login** en `3. Definition` tiene URL exacta, verbo `POST`, `Content-Type: application/json` y **no** tiene `X-Token`.
- [ ] **Acciones protegidas** (`CreateTicket`/`PostTicket`, `GetTickets`) tienen `X-Token` definido en `Headers`.
- [ ] **Políticas** (`SetAuthHeader` / `SetAuth`) están revisadas para no bloquear el `Login`.
- [ ] Tras editar el conector, se ha pulsado **Update connector**.
- [ ] En Power Apps, `Login` guarda el token con `Set(varToken; ...)` y las siguientes llamadas usan `'X-Token': varToken`.