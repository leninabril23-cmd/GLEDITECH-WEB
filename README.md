# GLEDITECH — Web corporativa V4

Esta versión utiliza el logotipo original aportado por GLEDITECH, recortado **proporcionalmente a formato cuadrado** para que se muestre completo, sin deformación ni estiramiento diferencial. El tamaño de exportación es 1600×1600 píxeles con remuestreo de alta calidad. No es vectorial: la nitidez máxima continúa limitada por el archivo de origen.

Se actualizó la portada con una fotografía real, se reorganizó la galería, se conservaron los cuatro videos y los contactos oficiales, y se revisaron los estilos para escritorio y móvil.

## Publicar como sitio estático en Render

El archivo `render.yaml` configura un **Static Site** que publica la carpeta `public/`, sin ejecutar `server.js` ni mantener un proceso Node.js encendido. La web corporativa no requiere base de datos ni variables `ADMIN_PASSWORD` / `DATABASE_URL`. Esta configuración es para la web corporativa, no para un sistema administrativo.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https%3A%2F%2Fgithub.com%2Fleninabril23-cmd%2FGLEDITECH-WEB)

### Activar la publicación

1. Iniciar sesión en **la cuenta y el espacio de trabajo de Render donde se desea publicar GLEDITECH**.
2. Pulsar **Deploy to Render** y revisar la propuesta: un único sitio estático llamado `gleditech-estatica-20261203`, desde la rama `main`, sin bases de datos ni servidores de pago.
3. Aprobar con **Deploy Blueprint**. Si Render solicita conectar GitHub, autorizar el repositorio `leninabril23-cmd/GLEDITECH-WEB`.
4. Abrir la nueva dirección asignada por Render y comprobar el menú, la galería, las fotografías, los videos y los botones de contacto.
5. Actualizar el enlace compartido con los clientes o configurar el dominio propio después de verificar la nueva publicación. Conservar la página anterior hasta completar ese cambio.

**Si ya existe un Blueprint vinculado a este `render.yaml`, revisar primero su sincronización y sus servicios antes de crear otro.** Con Auto Sync activado, Render puede aplicar la actualización del archivo automáticamente. No crear una segunda publicación si el sitio estático ya aparece en el espacio de trabajo.

Guardar este archivo en GitHub **no convierte el Web Service anterior en un sitio estático ni cambia su dirección**. El nombre `gleditech-estatica-20261203` es distinto del nombre anterior, `gleditech-web-corporativa`, para preparar una publicación separada. Esta configuración no elimina el servicio anterior. En una primera publicación sin Blueprint conectado, se debe aprobar la creación en Render.

### Configuración incluida

- Carpeta publicada: `public/`.
- Comando de construcción: comprueba que existan `index.html`, `styles.css`, `app.js` y `config.js` dentro de `public/`; no compila ni instala paquetes.
- Variable `SKIP_INSTALL_DEPS=true`: omite la instalación automática de dependencias.
- `autoDeployTrigger: commit`: prepara actualizaciones automáticas para este repositorio propio cuando la integración con GitHub esté habilitada.
- Filtro de publicación: `public/**` y `render.yaml`. Los cambios que afecten únicamente a este README no requieren publicar otra vez el sitio estático.
- Sin `startCommand`, `healthCheckPath`, plan de cómputo, base de datos, disco persistente ni tareas de visitas automáticas.

Los sitios estáticos se entregan desde la red de distribución de Render y no necesitan despertar un servidor después de un período sin visitas. **Siguen sujetos a los límites de transferencia de datos y minutos de publicación de la cuenta**: no significan consumo cero, transferencia ilimitada ni disponibilidad garantizada para siempre. Revisar el consumo en **Billing**, especialmente por la carga y reproducción de videos.

### Desarrollo local y compatibilidad

`package.json` y `server.js` se conservan sin cambios para pruebas locales y compatibilidad con el servicio anterior. Para abrir localmente con Node.js:

```sh
npm start
```

Abrir `http://localhost:10000` si no se ha definido otra variable `PORT`. **No configurar `npm start` como comando de inicio del sitio estático.** La ruta `/health` del servidor anterior no es necesaria para esta publicación estática.

### Editar el contenido

- Contenido y estructura: `public/index.html`.
- Estilos: `public/styles.css`.
- Datos de contacto: `public/config.js`.
- Interacciones y galería: `public/app.js`.
- Fotografías, logotipos y videos: `public/assets/`.

Esta actualización de alojamiento conserva los archivos de `public/` sin modificaciones.

Documentación oficial: [sitios estáticos](https://render.com/docs/static-sites), [referencia de Blueprint](https://render.com/docs/blueprint-spec), [Deploy to Render](https://render.com/docs/deploy-to-render) y [sincronización y gestión de recursos](https://render.com/docs/infrastructure-as-code).

**Contactos:** 0959417944 · 0992971814 · gleditech@icloud.com · instagram.com/gleditech_ingenieria

**Nota:** las fotos y videos son archivos proporcionados por el usuario; la ilustración de equipo se distingue de evidencia fotográfica. El diseño no adjudica cifras ni acreditaciones no verificadas.
