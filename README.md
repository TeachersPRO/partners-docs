<br>
<img src="/images/teacherspro-logo.png" width="600" height="100" alt="logo">

# TeachersPro Partners API - Documentación

En este repositorio podrás encontrar la documentación de la API de Partners
tanto en Swagger como en Postman.

Podrás hacer uso realizando los siguientes pasos:

## 1. Obtén el Api Key para el uso de la API.

Para poder hacer uso de nuestra API de Partners TeachersPro. Deberás solicitar el registro
de tu cuenta a través de [contact@teacherspro.com](mailto:contact@teacherspro.com).

Una vez completado tu registro, recibirás un correo electrónico con la `API_KEY` para hacer uso
de la API. Esta clave deberás reemplazarla o asignarla donde corresponda.

## 2. Escoge el medio por el cual deseas usar nuestra API.

### 2.1. Postman

- Descarga el archivo `TeachersPro - Partners API - Public.postman_collection.json`
- Importa el JSON en Postman (Web o App local).
  - Ajusta las variables de entorno. Deberás asignar tu `API_KEY` que recibiste previamente
  en el correo electrónico de bienvenida.
  <img src="/images/img.png" width="512" height="300" alt="variables de entorno">
- Una vez configurada las variables de entorno, podrás hacer uso de los endpoints de la API.

  <img src="/images/img_1.png" width="290" height="228" alt="variables de entorno">

### 2.2. Swagger UI

- Descarga el archivo `swagger.yml` o copia su contenido.
- En tu navegador, abre la web de Swagger Editor: [https://editor.swagger.io/](https://editor.swagger.io/)
- Asigna tu `API_KEY` en el apartado de `Authorize`
  <img src="/images/img_2.png" width="490" height="250" alt="variables de entorno">
  <img src="/images/img_3.png" width="490" height="250" alt="variables de entorno">
- Una vez asignado el valor del `API_KEY`, presiona el botón `Authorize` y ya podrás hacer uso de los endpoints.

**NOTA:** Las versiones de Swagger UI en el entorno local, no funcionan correctamente. Esto debido a que funcionan en un
entorno de `localhost`, por lo que el `header: Authorization` no se envía en protocolo HTTP inseguro. Recomendamos el uso
de [Swagger Editor](https://editor.swagger.io/) para hacer uso correcto de nuestra API.

## Soporte

Contactanos para poder recibir soporte con respecto al uso de nuestra API.

Puedes escribirnos a través del correo electrónico: [contact@teacherspro.com](mailto:contact@teacherspro.com).

Estaremos complacidos de poder brindarte toda la ayuda y asesoría posible.

ATTE:

El equipo de TeachersPro.

<img src="/images/teacherspro-icon.png" width="60" height="55" alt="logo">
