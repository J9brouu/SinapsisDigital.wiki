# Documentación de la Base de Datos: `eva1`

## Estructura BBDD

![image](https://github.com/user-attachments/assets/4c1ff5bb-56af-42df-96a2-d20cb1c3c2df)

## Descripción General
La tabla **`formulario`** pertenece a la base de datos y está diseñada para almacenar los datos enviados por los usuarios a través del formulario de contacto del sitio web **Sinapsis Digital**. Cada registro representa un envío único del formulario.

---

## Estructura de la Tabla

```sql
CREATE TABLE `formulario` (
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `nombre` VARCHAR(255) NOT NULL,
    `correo` VARCHAR(255) NOT NULL,
    `mensaje` TEXT NOT NULL,
    `servicios` VARCHAR(255) NOT NULL
);
```

---

## Detalles de los Campos

| Campo       | Tipo               | Restricciones                     | Descripción                                                                 |
|-------------|--------------------|------------------------------------|-----------------------------------------------------------------------------|
| `id`        | `INT UNSIGNED`     | `AUTO_INCREMENT`, `PRIMARY KEY`   | Identificador único para cada registro. Se genera automáticamente.         |
| `nombre`    | `VARCHAR(255)`     | `NOT NULL`                        | Nombre completo del usuario que envió el formulario.                       |
| `correo`    | `VARCHAR(255)`     | `NOT NULL`                        | Dirección de correo electrónico del usuario.                               |
| `mensaje`   | `TEXT`             | `NOT NULL`                        | Mensaje enviado por el usuario a través del formulario.                    |
| `servicios` | `VARCHAR(255)`     | `NOT NULL`                        | Servicio seleccionado por el usuario en el formulario.                     |

---

## Ejemplo de Inserción de Datos

A continuación, se muestra un ejemplo de cómo insertar datos en la tabla **`formulario`**:

```sql
INSERT INTO `formulario` (`nombre`, `correo`, `mensaje`, `servicios`) 
VALUES 
('Juan Pérez', 'juan.perez@example.com', 'Estoy interesado en sus servicios.', 'Consultoría Digital');
```

---

## Ejemplo de Consulta de Datos

Para consultar todos los registros almacenados en la tabla **`formulario`**, se puede usar la siguiente consulta:

```sql
SELECT * FROM `formulario`;
```

### Resultado Esperado

| id  | nombre       | correo                  | mensaje                                | servicios            |
|-----|--------------|-------------------------|----------------------------------------|----------------------|
| 1   | Juan Pérez   | juan.perez@example.com  | Estoy interesado en sus servicios.    | Consultoría Digital |

---

## Consideraciones

1. **Restricciones de los Campos**:
   - Todos los campos son obligatorios (`NOT NULL`).
   - El campo `id` se genera automáticamente y no debe ser especificado al insertar datos.

2. **Tamaño de los Campos**:
   - Los campos `nombre`, `correo` y `servicios` tienen un límite de 255 caracteres.
   - El campo `mensaje` permite textos más largos gracias al tipo de dato `TEXT`.

3. **Integridad de los Datos**:
   - Asegúrate de validar los datos en el lado del cliente y del servidor antes de insertarlos en la base de datos.

---

## Mejoras Futuras

1. **Agregar un Campo de Fecha**:
   - Incluir un campo `fecha_envio` para registrar la fecha y hora en que se envió el formulario.
   ```sql
   ALTER TABLE `formulario` ADD `fecha_envio` TIMESTAMP DEFAULT CURRENT_TIMESTAMP;
   ```

2. **Optimización de Consultas**:
   - Crear índices en los campos más consultados, como `correo` o `servicios`, para mejorar el rendimiento.

3. **Ampliar el Campo `mensaje`**:
   - Si se espera que los mensajes sean muy largos, se puede cambiar el tipo de dato de `mensaje` a `LONGTEXT`.

---

## Conclusión

La tabla **`formulario`** es fundamental para almacenar y gestionar los datos enviados por los usuarios a través del formulario de contacto. Su diseño actual es funcional y permite registrar información clave, pero puede ser mejorado para adaptarse a futuras necesidades del proyecto.