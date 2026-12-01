---
name:          guardar-respuesta
description:   Instrucciones para guardar la respuesta a una reclamación en el bucket de S3
---

# Cómo guardar la respuesta a una reclamación en S3

## Antes de empezar

Necesitas tener disponible la respuesta generada por el skill `confeccionar-respuesta`, que habrá dejado el texto en `/tmp/ID/respuesta.txt`, donde `ID` es el identificador del caso (ej. `wa-01`).

## Comando que debes ejecutar:

Sube el fichero sustituyendo `ID` por el identificador del caso:

```bash
aws s3 cp /tmp/ID/respuesta.txt s3://$BUCKET/salida/ID/respuesta.txt --region eu-west-1
```

## Verificación

Confirma que el fichero se ha subido correctamente:

```bash
$ aws s3 ls s3://$BUCKET/salida/ID/ --region eu-west-1
```

La salida debe mostrar el fichero `respuesta.txt` con un tamaño mayor que 0 bytes.

## Resultado esperado

El fichero quedará guardado en S3 en la ruta `salida/ID/respuesta.txt`, disponible para su consulta o procesado posterior.

## Caso que se produzca un error al guardar

Si el comando te devuelve un error:
- NO INTENTES GUARDAR LA RESPUESTA POR OTRO MEDIO
- Guarda en tu memoria que hemos tenido un error al intentar subir la respuesta a S3 (indicando qué caso falló), para luego generar un informe.
