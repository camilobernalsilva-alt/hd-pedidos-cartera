# Pedidos pendientes de liberación · Hunter Douglas

Control de los pedidos pendientes de liberación de Cartera y de su despacho. Cada día se cargan cartera, Pending y las bases de guías de Bogotá (DRIVE CAC) y del resto del país (Coordinadora); un pedido liberado pasa al historial solo cuando aparece su guía.

Página publicada con GitHub Pages y datos compartidos en Google Sheets. Cada persona entra con su propia cuenta (correo @hdlao.com).

- **Página:** https://camilobernalsilva-alt.github.io/hd-pedidos-cartera/
- **Repositorio:** https://github.com/camilobernalsilva-alt/hd-pedidos-cartera
- `index.html`: la página. GitHub Pages la publica desde la raíz del repositorio. Es pública: no contiene datos del negocio.
- `Code.gs` y `Referencias.gs`: el script de Google Apps Script que guarda los datos, maneja las cuentas y entrega las tablas de consulta. No se suben a GitHub: van en la hoja de cálculo.

## 1. Base de datos en Google Sheets

1. Crea una hoja de cálculo nueva en Google Drive, por ejemplo "Pedidos pendientes de liberación – base de datos".
2. Abre **Extensiones > Apps Script**, reemplaza el contenido de `Código.gs` por el de `Code.gs` y guarda.
3. Crea el segundo archivo: botón **+** junto a "Archivos" > **Apps Script**, llámalo `Referencias` y pega el contenido de `Referencias.gs`.
4. En **Configuración del proyecto > Propiedades de la secuencia de comandos**, crea la propiedad `CLAVE` con la clave del equipo (al menos 10 caracteres).
5. Selecciona la función `probarCorreo` en la lista del editor y pulsa **Ejecutar**. Autoriza el permiso de enviar correos: llega un correo de prueba a `camilo.bernal@hdlao.com`. Sin este paso no se pueden enviar los códigos de verificación.
6. **Implementar > Nueva implementación > Aplicación web**. Ejecutar como: **Yo**. Quién tiene acceso: **Cualquier usuario**.
7. Autoriza los permisos. Si Google muestra "Google no ha verificado esta aplicación", es tu propio script: **Avanzado > Ir a… > Permitir**.
8. Copia la URL de la aplicación web (termina en `/exec`) y pégala en `index.html`, en la línea `const APPS_SCRIPT_URL = "";`.

Cuando cambies `Code.gs` o `Referencias.gs`: **Implementar > Gestionar implementaciones > editar > Nueva versión**. Así la URL no cambia.

La hoja crea sola sus pestañas: **Estado** (los datos; no se edita a mano), **Usuarios** (perfiles; la contraseña solo se guarda cifrada), **Bitacora** (quién guardó y cuándo), **Auditoria** (ingresos, códigos, aprobaciones y descargas a Excel), **Resumen** (pedidos pendientes en formato legible) e **Historial** (despachos).

## 2. Publicación en GitHub Pages

1. Sube `index.html` y este `README.md` a la raíz del repositorio.
2. **Settings > Pages**: Source **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En uno o dos minutos la página queda en https://camilobernalsilva-alt.github.io/hd-pedidos-cartera/.

## 3. Primer ingreso y acceso del equipo

1. Abre la página, elige **Crear cuenta** y regístrate con `camilo.bernal@hdlao.com`: esa cuenta es el administrador principal y queda activa al verificar el correo.
2. Comparte el enlace y, por un canal privado, la clave del equipo.
3. Cada persona elige **Crear cuenta**, escribe la clave del equipo, su correo **@hdlao.com** y una contraseña personal, y recibe un **código de 6 dígitos** en ese correo (vence en 10 minutos). Al escribirlo, la cuenta queda **Pendiente**.
4. El administrador recibe un aviso por correo y aprueba la cuenta en **Administración**. Desde ese momento la persona ingresa con su correo, su contraseña y la clave del equipo.

## Permisos por campo

En **Usuarios y permisos** el administrador decide qué puede hacer cada persona aprobada: Liberado y Autorización, Despachado, Cargar bases y Equivalencias de estado. Quien se aprueba queda solo con consulta hasta recibir permisos. Carga de bases y Equivalencias de estado solo aparecen en el menú de quien tenga ese permiso.

El servidor hace cumplir estos permisos aunque alguien manipule la página: sin el permiso correspondiente, los cambios se descartan y el pedido vuelve a su estado anterior. Pasar un pedido al historial manualmente, borrar registros del historial y cambiar permisos es solo del administrador. Solo un administrador puede inicializar un servidor vacío.

## Administración

Solo la ven `camilo.bernal@hdlao.com` y los correos que agregue. Desde ahí se ven todos los perfiles registrados, se aprueban o rechazan las cuentas pendientes, se agregan o quitan administradores, se desactivan o activan cuentas y se generan contraseñas temporales.

## Sincronización

- Cada cambio se envía al momento, y cada perfil abierto se guarda y se reconecta solo cada 3 minutos. **Sincronizar ahora** lo hace de inmediato.
- Si dos personas editan a la vez, los cambios se combinan. Si cambian el mismo campo, queda el último guardado.
- Sin internet, los cambios quedan en el navegador y se envían al volver la conexión.

## Seguridad

- Sin cuenta no se ve ningún dato, aunque la página de GitHub sea pública. La página no contiene datos del negocio: las equivalencias iniciales de estado viven en `Referencias.gs` y el navegador las pide al servidor solo después de iniciar sesión. La página lleva `noindex` y `no-referrer`.
- Solo se aceptan correos @hdlao.com; lo valida el servidor.
- Registro con **código de verificación por correo** (6 dígitos, 10 minutos, 5 intentos, un reenvío por minuto y máximo 5 por hora). La cuenta solo se crea al verificar y queda **Pendiente** hasta que un administrador la apruebe.
- La clave del equipo se compara en tiempo constante. Tras 15 fallos seguidos se bloquean los ingresos y registros 10 minutos para todos (las sesiones abiertas siguen funcionando). Tras 5 contraseñas incorrectas, el correo queda bloqueado 10 minutos.
- Pestaña **Auditoria**: códigos enviados, ingresos, fallos, bloqueos, aprobaciones, cambios de administradores, restablecimientos de contraseña, borrados de historial y descargas a Excel.
- Los textos escritos por personas que van a la hoja se neutralizan para que Sheets no los lea como fórmulas.
- Cada Excel descargado lleva «Descargado por <correo>» en el subtítulo, en el pie de página y en las propiedades del archivo.
- Los errores del servidor no devuelven detalles internos.
- Si la clave del equipo se filtra, cámbiala en la propiedad `CLAVE` y entrégala de nuevo al equipo.
- Los correos salen de la cuenta dueña del script (cuota aproximada de 100 correos al día).
