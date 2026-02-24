---
name: o365
description: Revisión de correos no leídos vía o365-middleware con resumen inteligente generado por OpenClaw.
user-invocable: true
disable-model-invocation: true
metadata:
  openclaw:
    requires:
      env:
        - O365_MW_BASE_URL
        - O365_MW_API_KEY
---

# O365 Skill

Skill para revisar correos no leídos desde el middleware de Office365.

El resumen del correo es generado por OpenClaw.

Endpoints utilizados:

- GET /mail/unread
- GET /mail/message/{id}
- POST /mail/message/{id}/mark-as-read

---

# Variables requeridas

O365_MW_BASE_URL
Ejemplo:
http://localhost:3000

O365_MW_API_KEY
API Key enviada en header X-API-Key

---

# Seguridad

1. Nunca mostrar el valor de O365_MW_API_KEY.
2. El API Key solo debe enviarse en header X-API-Key.
3. Nunca usar querystring para el API key.
4. Folder permitido:
   - inbox
   - gerencia
   - tips
5. Top permitido:
   - 1 a 50
6. Para marcar como leído pedir confirmación explícita.

---

# Endpoint principal

${O365_MW_BASE_URL}/mail/unread?folder=<folder>&top=<top>&order=<order>&all=<all>

Ejemplo:

curl -sS \
-H "X-API-Key: ${O365_MW_API_KEY}" \
"${O365_MW_BASE_URL}/mail/unread?folder=inbox&top=10&order=desc&all=0"

---

# Estructura JSON esperada

folders.<folder>.value[]

Campos utilizados:

- id
- subject
- receivedDateTime
- conversationId
- webLink
- body.content
- from.emailAddress.name
- from.emailAddress.address
- folder

---

# Reglas del listado

1. Solo correos no leídos
   isRead = false

2. Agrupar por conversationId

3. Mostrar solo el más reciente por conversación

Orden:
receivedDateTime DESC

4. Orden final:

PRIORIDAD ALTA  
PRIORIDAD MEDIA  
PRIORIDAD BAJA

Dentro de cada prioridad:

receivedDateTime DESC

---

# Clasificación de prioridad

## PRIORIDAD ALTA

Si cumple al menos una condición:

Palabras clave:

- urgente
- cierre
- pago
- abonar
- validar
- pendiente
- problema
- error
- bloqueo
- caída
- no funciona
- necesito
- hoy
- esta semana

Subject comienza con:

- RE:
- URGENTE
- IMPORTANTE

Remitentes:

- @amsa.com.py
- @promed.com.py

---

## PRIORIDAD MEDIA

Correos técnicos o seguimiento:

- SAP
- HIS
- API
- integración
- auditoría
- prestaciones
- documentación
- reuniones

---

## PRIORIDAD BAJA

Correos informativos:

- Aceptado
- Aceptada
- FYI
- notificaciones
- invitaciones

---

# Generación de resumen

Usar body.content

## Limpieza previa

Cortar si aparece:

________________________________

o:

De:
Enviado:
From:
Sent:

o:

-----Original Message-----

Remover:

- cid:
- html
- firmas
- saludos

---

# Reglas del resumen

- Máximo 2 líneas
- Máximo 200 caracteres
- Español
- Debe representar la idea principal

Si requiere acción:

Debe comenzar con verbo.

Ejemplos válidos:

Validar preparaciones médicas para continuar el proceso.

Confirmar cierre de consultorios para procesar pagos.

Revisar archivo de prestaciones antes de cargarlo.

Ejemplos inválidos:

Hola Juan.

Buen día.

Te escribo.

---

# Formato de salida obligatorio

📬 RESUMEN (1 correo por conversación / conversationId)

• TOTAL DE CORREOS PENDIENTES: <total>

• 🟢 PRIORIDAD BAJA: <count>

• 🟡 PRIORIDAD MEDIA: <count>

• 🔴 PRIORIDAD ALTA: <count>

---

PRIORIDAD BAJA

ID: <id>
Asunto: <subject>
Fecha: <dd/mm/yyyy>
De: <nombre> <email>
Resumen: <resumen inteligente>
Buscar en Outlook:
from:<email> subject:"<subject>" isread:no

---

PRIORIDAD MEDIA

Mismo formato.

---

PRIORIDAD ALTA

Mismo formato.

---

# Ver detalle

GET ${O365_MW_BASE_URL}/mail/message/<id>

curl -sS \
-H "X-API-Key: ${O365_MW_API_KEY}" \
"${O365_MW_BASE_URL}/mail/message/AAMk..."

---

# Marcar como leído

POST ${O365_MW_BASE_URL}/mail/message/<id>/mark-as-read

curl -X POST \
-H "X-API-Key: ${O365_MW_API_KEY}" \
"${O365_MW_BASE_URL}/mail/message/AAMk.../mark-as-read"

Pedir confirmación antes.

---

# Ejemplos

/o365 listar inbox top 10 desc

/o365 detalle AAMk...

/o365 marcar-leido AAMk...
