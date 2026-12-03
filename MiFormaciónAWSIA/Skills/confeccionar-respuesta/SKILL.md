---
name:          confeccionar-respuesta
description:   Instrucciones para confeccionar la respuesta a una reclamación usando Amazon Bedrock con Amazon Nova Lite
---

# Cómo confeccionar la respuesta a una reclamación

Vas a usar **Amazon Bedrock** con el modelo **Amazon Nova Lite**.
NO REDACTES LA RESPUESTA POR TU CUENTA!
GUARDA SIEMPRE LA RESPUESTA EN EL IDIOMA EN EL QUE ESTABA ESCRITA LA RECLAMACIÓN.

## Antes de empezar

Necesitas tener disponibles los siguientes datos, obtenidos por los skills anteriores:
- El texto original de la reclamación (en `/tmp/ID/mensaje.txt`).
- Los datos extraídos del cliente (nombre, email, etc.).
- El nivel de enfado medido (`bajo`, `medio` o `alto`).

## Comando que debes ejecutar:

1. Guarda el prompt en el fichero `/tmp/prompt-respuesta.json` con este contenido, sustituyendo los valores entre `<>`:

```bash
$ cat > /tmp/prompt-respuesta.json << 'EOF'
{
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "text": "Eres un agente de atención al cliente profesional y empático. Debes redactar una respuesta formal a la siguiente reclamación.\n\nDatos del cliente:\n- Nombre: <NOMBRE>\n- Nivel de enfado: <NIVEL_ENFADO>\n\nTexto de la reclamación:\n<TEXTO_RECLAMACION>\n\nInstrucciones para redactar la respuesta:\n- Saluda al cliente por su nombre.\n- Muestra empatía acorde al nivel de enfado: si es alto, muestra más comprensión y disculpas; si es medio, un tono conciliador; si es bajo, un tono amable y directo.\n- Confirma que has recibido su reclamación y que se va a gestionar.\n- Cierra con una despedida profesional.\n- El idioma de la respuesta debe ser el mismo que el de la reclamación."
        }
      ]
    }
  ]
}
EOF
```

2. Ejecuta el comando de invocación del modelo usando el cliente de aws, que tienes instalado en tu entorno.
3.
En el siguiente codigo basch antes de ejecutarlo tienes que saber si el modelo es el que esta ejecutando el agente, en caso de que sea diferente tienes que cambiar el codigo para que coincida con el modelo que tiene el agente asignado.
```bash
$ aws bedrock-runtime invoke-model \
  --region us-east-1 \
  --model-id amazon.nova-lite-v1:0 \
  --body file:///tmp/prompt-respuesta.json \
  --cli-binary-format raw-in-base64-out \
  /tmp/respuesta-raw.json && \
  cat /tmp/respuesta-raw.json | python3 -c "import sys,json; print(json.load(sys.stdin)['output']['message']['content'][0]['text'])" \
  > /tmp/ID/respuesta.txt && cat /tmp/ID/respuesta.txt
```

## Salida del comando

El comando dejará la respuesta redactada en `/tmp/ID/respuesta.txt` y la mostrará por pantalla.

## Cómo debes ajustar el tono según el nivel de enfado

| Nivel de enfado | Tono de la respuesta                                                        |
|-----------------|-----------------------------------------------------------------------------|
| `bajo`          | Amable y directo. Breve agradecimiento por contactar.                      |
| `medio`         | Conciliador. Reconoce las molestias y ofrece solución.                     |
| `alto`          | Muy empático. Disculpas explícitas, compromiso claro de resolución urgente. |

## Caso que se produzca un error al confeccionar la respuesta

Si el comando te devuelve un error:
- NO REDACTES LA RESPUESTA POR TU CUENTA
- Guarda en tu memoria que hemos tenido un error al invocar Bedrock, para luego generar un informe.
