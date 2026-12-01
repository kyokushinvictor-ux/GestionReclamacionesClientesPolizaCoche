---
name:          extraer-datos
description:   Instrucciones para extraer los datos identificativos de un cliente a partir del texto de una reclamación
---

# Cómo extraer los datos de un cliente de una reclamación de texto

Vas a usar **Amazon Comprehend** (detección de entidades).
NO EXTRAIGAS LOS DATOS POR TU CUENTA!

## Antes de empezar: obtener el fichero de la reclamación

Usa el skill `obtener-datos-s3` para descargar el fichero de la reclamación a `/tmp/reclamacion.txt` antes de continuar.

## Comando que debes ejecutar:

1. Ejecuta el comando de detección de entidades usando el cliente de aws, que tienes instalado en tu entorno.

```bash
$ aws comprehend detect-entities --region eu-west-1 --language-code es --text file:///tmp/reclamacion.txt --query 'Entities[].[Text,Type]' --output text
```

## Salida del comando de extracción de datos

Ese comando te devolverá, para cada entidad detectada, el texto exacto y su tipo. Los tipos que puede devolver son:
- `PERSON`: nombre completo del cliente.
- `LOCATION`: dirección, ciudad, provincia o país.
- `DATE`: fechas mencionadas en la reclamación.
- `QUANTITY`: cantidades o importes económicos.
- `OTHER`: otros datos como referencias, números de pedido, matrículas, etc.

Ejemplo de salida:

```
Juan García López    PERSON
Calle Mayor 12       LOCATION
28001                OTHER
Madrid               LOCATION
2024-03-15           DATE
1234-BCF             OTHER
150 euros            QUANTITY
```

## Datos que debes extraer

Extrae específicamente los siguientes datos del cliente a partir de las entidades detectadas y del texto completo de la reclamación:

| Campo              | Descripción                                                        |
|--------------------|--------------------------------------------------------------------|
| `nombre`           | Nombre completo del cliente                                        |
| `email`            | Dirección de correo electrónico (patrón: texto@texto.ext)         |
| `telefono`         | Número de teléfono (fijo o móvil)                                  |
| `dni_nif`          | DNI, NIE o NIF del cliente                                         |
| `matricula`        | Matrícula del vehículo, si se menciona                             |
| `numero_contrato`  | Número de contrato, póliza o referencia de cliente                 |
| `numero_pedido`    | Número de pedido o de expediente                                   |
| `direccion`        | Dirección postal completa (calle, número, piso)                   |
| `codigo_postal`    | Código postal                                                      |
| `ciudad`           | Ciudad o municipio                                                 |
| `fecha`            | Fecha o fechas mencionadas en la reclamación                       |
| `importe`          | Cantidad o importe económico reclamado                             |

> **Nota:** el email, el teléfono, el DNI/NIF y la matrícula no siempre son detectados como entidades por Comprehend. Búscalos también directamente en el texto completo de `/tmp/reclamacion.txt` usando estos patrones:
> - Email: `\S+@\S+\.\S+`
> - Teléfono: secuencias de 9 dígitos, con o sin espacios o guiones
> - DNI/NIF: 8 dígitos seguidos de una letra (ej. `12345678A`)
> - Matrícula: formato español actual `0000-AAA` o antiguo `A-0000-AA`

## Cómo debes presentar los datos extraídos

Devuelve los datos en una tabla con dos columnas: campo y valor.
Si un dato no aparece en la reclamación, escribe `no especificado`.

## Caso que se produzca un error al extraer los datos

Si el comando te devuelve un error:
- NO EXTRAIGAS LOS DATOS POR TU CUENTA
- Marca todos los campos como `no especificado`
- Guarda en tu memoria que hemos tenido un error en la extracción de entidades, para luego generar un informe.
