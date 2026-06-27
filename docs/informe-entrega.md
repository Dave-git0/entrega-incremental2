# Informe de entrega - Semana 14

## 1. Datos generales

* **Nombre del estudiante o equipo:** Juan David Rodríguez García
* **Integrantes:** Juan David Rodríguez García
* **Fecha:** 27 de junio de 2026
* **Nombre del proyecto:** Sistema Web de Registro de Participantes

---

## 2. Incremento funcional entregado

En esta versión se mejoró el formulario de registro implementando validaciones más completas para evitar datos incorrectos, se optimizó la interfaz para facilitar su uso y se verificó el correcto almacenamiento de la información utilizando JSON Server.

---

## 3. Instalación y ejecución

**Comandos usados:**

```bash
npm install
npm run start
```

**Resultado obtenido:**

Las dependencias se instalaron correctamente, el servidor inició sin inconvenientes y la aplicación se ejecutó en el navegador permitiendo registrar, validar y almacenar la información de los participantes.

---

## 4. Cambios realizados

### HTML

Se mejoró la estructura del formulario, se ajustaron etiquetas para los campos y se agregaron atributos que favorecen la accesibilidad y la validación.

### CSS

Se mejoró la apariencia visual del formulario, el contraste de colores, el diseño responsive y la presentación de los mensajes de error.

### JavaScript

Se fortalecieron las validaciones del formulario, se mejoraron los mensajes mostrados al usuario y se corrigieron pequeños errores durante el registro de información.

### Base de datos `db.json`

Se verificó el almacenamiento correcto de los registros y la estructura de los datos generados por JSON Server.

---

## 5. Validaciones implementadas

| Campo        | Regla aplicada                         | Evidencia                              |
| ------------ | -------------------------------------- | -------------------------------------- |
| Nombre       | Obligatorio y sin caracteres inválidos | Formulario rechaza datos incorrectos   |
| Correo       | Formato de correo válido               | Mensaje de validación mostrado         |
| Teléfono     | Exactamente 10 dígitos numéricos       | Validación correcta antes del registro |
| Interés      | Selección obligatoria                  | No permite enviar vacío                |
| Comentario   | Longitud mínima requerida              | Mensaje informativo al usuario         |
| Autorización | Casilla obligatoria                    | Impide enviar sin aceptar              |

---

## 6. Pruebas realizadas

| Prueba                        | Resultado                  | Evidencia              |
| ----------------------------- | -------------------------- | ---------------------- |
| Enviar formulario vacío       | Mostró mensajes de error   | Captura del formulario |
| Escribir correo incorrecto    | Validación correcta        | Captura de error       |
| Escribir teléfono inválido    | Validación correcta        | Captura de error       |
| Guardar registro correcto     | Registro almacenado        | Captura de éxito       |
| Ver registro en JSON Server   | Registro visible           | Captura de JSON Server |
| Revisar consola del navegador | Sin errores críticos       | Captura de consola     |
| Probar vista móvil            | Diseño adaptable           | Captura en vista móvil |
| Ejecutar `npm run check`      | Verificación satisfactoria | Captura del resultado  |

---

## 7. Mejoras de usabilidad

1. Se mejoraron los mensajes de validación para orientar al usuario.
2. Se organizaron mejor los campos del formulario.
3. Se optimizó la navegación y lectura del contenido.

---

## 8. Mejoras de accesibilidad

1. Se agregaron etiquetas descriptivas a los campos.
2. Se mejoró el contraste entre texto y fondo.
3. Se verificó la correcta visualización en dispositivos móviles.

---

## 9. Optimización y organización

Se reorganizó el código para mantener una estructura más clara entre HTML, CSS y JavaScript, facilitando el mantenimiento del proyecto y mejorando la legibilidad del código.

---

## 10. Dificultades encontradas

Durante el desarrollo aparecieron errores relacionados con algunas validaciones y la conexión con JSON Server. Después de revisar el código y realizar varias pruebas se corrigieron las validaciones, se ajustó la configuración del servidor y se comprobó el correcto funcionamiento del sistema.

---

## 11. Reflexión final

Durante esta actividad aprendí la importancia de validar correctamente la información antes de almacenarla y de realizar pruebas constantes durante el desarrollo. También comprendí que una buena experiencia de usuario depende tanto del funcionamiento del sistema como de la claridad de los mensajes mostrados. Finalmente entendí que una aplicación web debe ser organizada, accesible y estar correctamente documentada para facilitar su mantenimiento y futuras mejoras.
