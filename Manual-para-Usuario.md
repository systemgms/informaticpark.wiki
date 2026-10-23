# 👤 Manual para Usuario

## 📌 Introducción
El **Usuario (Custodio)** es la persona responsable de uno o más activos informáticos. Con su cuenta puede consultar los activos que tiene a su cargo, ver su historial de traspasos y registrar el traspaso de un activo suyo a otro custodio. Esta cuenta la crea el administrador y debe estar vinculada a un custodio.

> Las capturas usan datos de ejemplo.

## 🧭 Navegación general
- [Consulta pública sin cuenta](#consulta-publica)
- [Acceso al sistema](#acceso)
- [Panel "Mis activos"](#panel)
- [Consultar mis activos](#mis-activos)
- [Traspasar un activo](#traspaso)
- [Cerrar sesión](#salir)
- [Preguntas frecuentes](#faq)

<a name="consulta-publica"></a>
## 🌐 Consulta pública sin cuenta

Cualquier persona puede consultar el inventario sin iniciar sesión.

1. En la página principal, pulsar **Consultar inventario**. También puedes entrar a las tarjetas **Activos** o **Custodios**, que muestran cuántos registros hay.

![Página principal](images/01-inicio-publico.png)

2. En **Activos** se listan Código, Nombre, Marca / Modelo y Ubicación. Usa el buscador ("Buscar por nombre, código o marca...").

![Consulta pública de activos](images/02-publico-activos.png)

3. En **Custodios** se listan Nombre y Unidad. Busca con "Buscar por nombre o unidad...".

![Consulta pública de custodios](images/03-publico-custodios.png)

<a name="acceso"></a>
## 🔐 Acceso al sistema

1. En la página principal, pulsar **Iniciar sesión**.
2. Ingresar el **Correo electrónico** y la **Contraseña** que te entregó el administrador y pulsar **Ingresar**.

![Inicio de sesión](images/04-login.png)

3. Si los datos son incorrectos aparecerá un mensaje en rojo. El sistema limita los intentos seguidos de inicio de sesión: si falla varias veces, espera un minuto antes de reintentar.
4. Si olvidaste tu contraseña, contacta al administrador.

<a name="panel"></a>
## 🏠 Panel "Mis activos"

Al ingresar verás el panel **Mis activos**:

- **Mis activos**: cantidad de bienes bajo tu custodia.
- **Valor total**: suma del valor actual de tus activos.
- **Traspasos pendientes de confirmar**: aparece una franja amarilla si alguien te envió un activo. Muestra el nombre del activo, su código y quién lo envió.

![Panel del usuario](images/20-panel-usuario.png)

En la barra superior ves tu nombre, tu rol (**Usuario**), un contador con el tiempo restante de la sesión y el botón **Salir**. Tu menú solo tiene la opción **Activos**.

<a name="mis-activos"></a>
## 📦 Consultar mis activos

1. Pulsar **Activos** en la barra superior.
2. Se listan únicamente los activos asignados a tu custodio: Código, Nombre del activo, Marca / Modelo, Ubicación, Condición y Valor actual.
3. Para buscar, escribe en "Buscar por nombre, código o marca..." o filtra por **Condición** (Bueno, Regular, Malo, En mantenimiento).
4. Si hay muchos resultados, usa la paginación al final de la lista.

![Mis activos](images/21-usuario-activos.png)

> Como Usuario no puedes crear, editar ni eliminar activos. Solo ves la acción **Traspasos**.

<a name="traspaso"></a>
## 🔁 Traspasar un activo

Puedes registrar el traspaso de un activo que esté a tu cargo.

1. En **Activos**, pulsar **Traspasos** en la fila del activo. Se abre el **Historial de traspasos**.
2. Pulsar **Nuevo traspaso**.
3. Completar **Iniciar traspaso**:
   - **Custodio receptor**: quien recibirá el bien (opcional, "Sin cambio de custodio").
   - **Ubicación destino**: nueva ubicación (opcional, "Sin cambio de ubicación").
   - **Observaciones**: motivo del traspaso, estado del bien, etc.
4. Pulsar **Registrar traspaso**. Para descartar, pulsar **Cancelar**.

![Nuevo traspaso](images/22-usuario-historial-traspaso.png)

5. El traspaso queda en estado **Pendiente**. El activo permanece contigo hasta que el receptor confirme la recepción. Si el receptor lo **rechaza**, el bien sigue con el custodio actual.
6. En el historial puedes filtrar por **Estado** (Pendiente, Completado, Rechazado) y por fechas (**Desde** y **Hasta**), y descargar el listado con **Exportar CSV**.

### Cuando te envían un activo
El panel muestra el aviso "traspaso pendiente de confirmar" con el enlace **Ver traspaso**. Los estados posibles son Pendiente, Completado y Rechazado. El receptor o el administrador confirman con **Confirmar recepción** o rechazan con **Rechazar**.

> Nota: mientras el activo aún no es tuyo, tu cuenta de Usuario no puede abrir su historial (aparece "Activo no encontrado"). En ese caso pide al administrador que confirme la recepción.

<a name="salir"></a>
## 🚪 Cerrar sesión
Pulsar **Salir** en la esquina superior derecha. La sesión también se cierra sola cuando el contador llega a cero; deberás volver a ingresar.

<a name="faq"></a>
## ❓ Preguntas frecuentes

- **No veo ningún activo.** Tu cuenta debe estar vinculada a un custodio con activos asignados. Pide al administrador que revise la vinculación.
- **Intenté ir a Usuarios, Custodios, Ubicaciones o Marca y no pude.** Esas secciones son solo del administrador.
- **Mi cuenta no ingresa.** Puede estar desactivada. Contacta al administrador.
