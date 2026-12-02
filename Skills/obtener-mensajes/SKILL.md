---
name:          obtener-mensajes
description:   Instrucciones para obtener los ficheros de un caso de reclamación desde el bucket de S3
---

# Cómo obtener los mensajes de un caso desde S3

## Identificador de caso

El **identificador del caso** es el nombre de la carpeta: `wa-01`, `wa-02`, `wa-03`...
Siempre se te indicará qué caso tienes que atender (por ejemplo: «Atiende el caso wa-01»).

## Bucket y estructura de ficheros

El bucket se construye a partir del nombre del alumno. Para obtenerlo ejecuta:

La variable ALUMNO debes obtenerla del nombre del usuario de la cuenta donde se esta ejecutando el agente.

```bash
$ ALUMNO=$(aws sts get-caller-identity --query Arn --output text | cut -d/ -f2)
$ export B="curso-ia-agente-${ALUMNO}-820634527231"
$ echo $B
```

La estructura dentro del bucket es la siguiente:

```
entrada/
    wa-NN/
        meta.json        siempre presente: hora y teléfono del cliente
        mensaje.txt      si el cliente escribió texto
        audio.mp3        si el cliente mandó una nota de voz
        imagen-1.jpg     si el cliente mandó fotos (imagen-2.jpg, imagen-3.jpg…)
    wa-02/
    ...

bbdd/
    clientes.json        copia de la base de datos de clientes

salida/
    wa-NN/               la rellena el agente con las respuestas generadas
```

## Comandos que debes ejecutar

### 1. Listar todos los ficheros del bucket

Para ver el contenido completo del bucket:

```bash
$ aws s3 ls "s3://$B/" --recursive --region eu-west-1
```

### 2. Listar los ficheros de un caso concreto

Para ver qué ficheros tiene el caso que vas a procesar (sustituye `wa-NN` por el identificador del caso):

```bash
$ aws s3 ls "s3://$B/entrada/wa-NN/" --region eu-west-1
```

### 3. Descargar todos los ficheros del caso y mostrar su contenido

Descarga en bloque todos los ficheros del caso a `/tmp/ID/`, lista lo que hay y muestra el contenido de `meta.json`, todo en un único comando (sustituye `ID` por el identificador del caso y `BUCKET` por el valor de `$B`):

```bash
$ mkdir -p /tmp/ID && aws s3 cp s3://$BUCKET/entrada/ID/ /tmp/ID/ --recursive --region eu-west-1 && ls /tmp/ID && cat /tmp/ID/meta.json
```

Los ficheros quedarán disponibles en:
- `/tmp/ID/meta.json` — siempre presente
- `/tmp/ID/mensaje.txt` — si el cliente escribió texto
- `/tmp/ID/audio.mp3` — si el cliente mandó una nota de voz
- `/tmp/ID/imagen-1.jpg` — si el cliente mandó fotos

### 4. Descargar la base de datos de clientes

Si necesitas consultar los datos del cliente en la base de datos:

```bash
$ aws s3 cp "s3://$B/bbdd/clientes.json" /tmp/clientes.json --region eu-west-1
```

## Qué debes comprobar tras la descarga

1. Comprueba que `meta.json` existe, ya que siempre está presente y contiene la hora y el teléfono del cliente.
2. Comprueba qué otros ficheros están disponibles (`mensaje.txt`, `audio.mp3`, `imagen-*.jpg`) para saber qué tipo de contenido ha enviado el cliente.
3. Informa de los ficheros encontrados antes de continuar con el siguiente skill.

## Caso que se produzca un error al descargar

Si cualquiera de los comandos te devuelve un error:
- NO INVENTES NI GENERES EL CONTENIDO DE LOS FICHEROS POR TU CUENTA
- Guarda en tu memoria que hemos tenido un error al intentar descargar los ficheros de S3 (indicando qué caso y qué fichero falló), para luego generar un informe.
