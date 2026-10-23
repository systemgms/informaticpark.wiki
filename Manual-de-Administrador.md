# 👑 Manual de Administrador

## 📌 Introducción
El **Administrador** gestiona todo el inventario de **Infopark**: activos, custodios, usuarios, ubicaciones, traspasos y la marca visual de la aplicación. Este manual describe cada pantalla y formulario del panel administrativo.

> Las capturas usan datos de ejemplo.

## 🧭 Navegación general
- [Acceso al sistema](#acceso)
- [Panel de administración](#panel)
- [Gestión de activos](#activos)
- [Traspasos de activos](#traspasos)
- [Gestión de custodios](#custodios)
- [Gestión de usuarios](#usuarios)
- [Gestión de ubicaciones](#ubicaciones)
- [Marca de la aplicación](#marca)
- [Consulta pública](#publico)
- [Preguntas frecuentes](#faq)

<a name="acceso"></a>
## 🔐 Acceso al sistema

1. En la página principal, pulsar **Iniciar sesión**.
2. Ingresar **Correo electrónico** y **Contraseña** y pulsar **Ingresar**.

![Inicio de sesión](images/04-login.png)

3. Si los datos son incorrectos se muestra un mensaje en rojo. El sistema limita los intentos seguidos (máximo 5 por minuto): si se agotan, espera un minuto.
4. La barra superior muestra tu nombre, el rol **Administrador**, un contador con el tiempo restante de sesión y el botón **Salir**. Al llegar el contador a cero la sesión se cierra y debes ingresar de nuevo.

> El primer administrador se crea por el equipo técnico al instalar el sistema. No existe registro público de cuentas.

<a name="panel"></a>
## 🏠 Panel de administración

Tras ingresar verás el **Panel de administración** con indicadores:

- **Activos**: total de bienes registrados.
- **Valor total del parque**: suma del valor actual de todos los activos.
- **Custodios**, **Usuarios** y **Ubicaciones** registrados.
- Un aviso amarillo si hay activos sin ubicación asignada.
- Si existen traspasos pendientes dirigidos a ti, aparecen listados con el enlace **Ver traspaso**.

![Panel de administración](images/05-panel-admin.png)

El menú superior da acceso a: **Usuarios**, **Custodios**, **Activos**, **Traspasar**, **Ubicaciones** y **Marca**.

<a name="activos"></a>
## 📦 Gestión de activos

### Listar y buscar
1. Pulsar **Activos**.
2. Busca con "Buscar por nombre, código o marca..." y filtra por **Condición** (Todas las condiciones, Bueno, Regular, Malo, En mantenimiento). Se muestra el número de resultados y la paginación.
3. La tabla muestra Código, Nombre del activo, Marca / Modelo, Ubicación, Condición y Valor actual, con acciones por fila: **Traspasos**, editar y eliminar.

![Lista de activos](images/06-activos-lista.png)

### Crear un activo
1. Pulsar **Nuevo activo**.
2. En **Ubicación en Morona Santiago** marca el punto en el mapa con un clic, o usa **Usar mi ubicación** (el navegador pedirá permiso). Luego elige **Cantón** y **Parroquia** (la parroquia se habilita al elegir el cantón).
3. En **Información del activo** completa:
   - **Nombre del activo** (obligatorio)
   - **Código de activo** (no puede repetirse)
   - **Marca**, **Modelo**, **Número de serie**
   - **Ubicación** (texto libre, por ejemplo "Oficina de Sistemas")
   - **Custodio responsable**
   - **Condición** (Bueno por defecto)
   - **Valor inicial** y **Valor actual** (no pueden ser negativos)
   - **Notas / Observaciones**
4. Pulsar **Guardar activo**.

![Formulario de nuevo activo](images/07-activo-nuevo.png)

### Editar un activo
1. En la lista, pulsar el ícono de edición de la fila.
2. Modificar los campos y pulsar **Guardar activo**. Desde esta pantalla también puedes abrir el **Historial de traspasos**.

![Editar activo](images/08-activo-editar.png)

### Eliminar un activo
Pulsar el ícono de papelera y confirmar en "Eliminar activo". La acción no se puede deshacer.

<a name="traspasos"></a>
## 🔁 Traspasos de activos

Un traspaso cambia el custodio y/o la ubicación de un activo. Queda **Pendiente** hasta que el receptor lo confirme.

### Traspaso individual
1. En **Activos**, pulsar **Traspasos** en la fila del activo (o **Historial de traspasos** dentro de la edición).
2. Pulsar **Nuevo traspaso** y completar **Custodio receptor**, **Ubicación destino** y **Observaciones**. Ambos destinos son opcionales ("Sin cambio de custodio", "Sin cambio de ubicación").

![Formulario de traspaso](images/09c-historial-formulario-lleno.png)

3. Pulsar **Registrar traspaso**. El movimiento aparece en la lista con estado **Pendiente**.

![Traspaso pendiente](images/09b-historial-traspaso-pendiente.png)

4. Quien debe actuar (el administrador o el custodio receptor) puede pulsar **Confirmar recepción** (con observaciones opcionales y **Confirmar**) o **Rechazar**. Al rechazar, el bien permanece con el custodio actual. Al confirmar, el activo pasa al nuevo custodio y/o ubicación.
5. En el historial puedes filtrar por **Estado** (Pendiente, Completado, Rechazado) y por **Desde** / **Hasta**, y descargar con **Exportar CSV**.

### Traspaso masivo
1. Pulsar **Traspasar** en el menú superior.
2. En **Seleccionar activos** busca y marca los activos, o usa **Seleccionar página actual**.
3. Completa **Datos del traspaso**: **Custodio receptor**, **Ubicación destino** y **Observaciones**.
4. Pulsar **Traspasar N activo(s)**. Para vaciar la selección, **Limpiar selección**.

![Traspaso masivo](images/10-traspaso-masivo.png)

Los traspasos masivos se agrupan: puedes confirmar o rechazar el grupo completo desde el historial ("Confirmar grupo", "Rechazar grupo").

<a name="custodios"></a>
## 🏢 Gestión de custodios

Un custodio es la persona responsable de uno o más activos.

1. Pulsar **Custodios**. La tabla muestra Nombre completo, Identificador y Unidad, con búsqueda y acciones de editar y eliminar.

![Lista de custodios](images/11-custodios-lista.png)

2. Para crear, pulsar **Nuevo custodio** y completar:
   - **Nombre completo** (obligatorio)
   - **Identificador (DNI/ID)** (obligatorio, único)
   - **Unidad/Departamento**
3. Pulsar **Guardar custodio**.

![Nuevo custodio](images/12-custodio-nuevo.png)

4. Al abrir un custodio se ve **Equipos asignados** (Código, Nombre del equipo, Marca, Modelo, N° Serie, Ubicación) y el botón **Editar custodio**.

![Equipos de un custodio](images/13-custodio-activos.png)

5. **Eliminar**: el sistema no permite eliminar un custodio que tenga activos asignados o traspasos pendientes. Reasigna sus activos primero.

<a name="usuarios"></a>
## 👥 Gestión de usuarios

Los usuarios son las cuentas de acceso. Hay dos roles: **Administrador** y **Usuario (Custodio)**.

1. Pulsar **Usuarios**. La lista muestra Nombre, Correo electrónico, Rol y Estado (Activo o Inactivo).

![Lista de usuarios](images/14-usuarios-lista.png)

2. Para crear una cuenta, pulsar **Nuevo usuario** y completar:
   - **Nombre completo** (obligatorio)
   - **Correo electrónico** (obligatorio, único)
   - **Contraseña** (obligatoria, mínimo 8 caracteres)
   - **Rol**: Usuario (Custodio) o Administrador
   - **Custodio vinculado**: para un Usuario, el custodio cuyos activos podrá ver y traspasar. Un custodio solo puede estar vinculado a un usuario.
   - **Usuario activo**: desmarcar para impedir el ingreso.
3. Pulsar **Guardar usuario**.

![Formulario de usuario](images/15b-usuario-nuevo-lleno.png)

![Usuario creado](images/14b-usuarios-lista-con-usuario.png)

4. Al editar, el campo se llama **Nueva contraseña**: déjalo vacío para conservar la actual.
5. **Eliminar** pide confirmación y no se puede deshacer. Para suspender el acceso sin borrar, desmarca **Usuario activo**.

> Un Usuario sin custodio vinculado no ve ningún activo.

<a name="ubicaciones"></a>
## 📍 Gestión de ubicaciones

Las ubicaciones son cantones y parroquias con coordenadas.

1. Pulsar **Ubicaciones**. La tabla muestra Cantón, Parroquia y Coordenadas.

![Lista de ubicaciones](images/16-ubicaciones-lista.png)

2. Pulsar **Nueva ubicación** y completar **Cantón**, **Parroquia**, **Latitud** y **Longitud**. Se requiere al menos un cantón o una parroquia; la latitud va entre -90 y 90 y la longitud entre -180 y 180.
3. Pulsar **Guardar ubicación**.

![Nueva ubicación](images/17-ubicacion-nueva.png)

4. Al eliminar una ubicación, los activos y custodios vinculados quedan sin ubicación.

<a name="marca"></a>
## 🎨 Marca de la aplicación

En **Marca** personalizas la identidad visual que ven todos los usuarios.

1. Pulsar **Marca**.
2. En **Identidad**: **Nombre de la aplicación**, **Logo (URL)** y **Favicon (URL)**. Puedes pegar una dirección o pulsar **Subir** para cargar un archivo (máximo 2 MB).
3. En **Colores**: **Color primario**, **Color secundario** y **Color de acento**.
4. La **Vista previa** muestra el resultado (botón primario, botón secundario y acento).
5. Pulsar **Guardar cambios**. Aparece "Marca actualizada correctamente".

![Marca de la aplicación](images/18-marca.png)

<a name="publico"></a>
## 🌐 Consulta pública

La página principal y las rutas de **Activos** y **Custodios** públicos se pueden ver sin iniciar sesión (consulta de solo lectura). Es el mismo contenido descrito en el [Manual para Usuario](Manual-para-Usuario#consulta-publica).

![Página principal](images/01-inicio-publico.png)

<a name="faq"></a>
## ❓ Preguntas frecuentes

- **Un usuario no ve activos.** Verifica que tenga un custodio vinculado y que ese custodio tenga activos.
- **No puedo eliminar un custodio.** Tiene activos asignados o traspasos pendientes.
- **Un usuario olvidó su contraseña.** Edita el usuario y escribe una **Nueva contraseña**.
- **Un traspaso pendiente no llega al receptor.** Revisa en el historial del activo que el estado sea Pendiente y que el custodio receptor tenga un usuario vinculado.
