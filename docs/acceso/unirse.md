# Unirse a un proyecto

**También si eres el/la responsable del proyecto:** aprobar tu proyecto no crea tu cuenta. Si vas a usar el clúster, pide tu cuenta con este formulario, con el enlace de invitación (o el código del proyecto) y tu llave SSH.

!!! abstract "In English: for external collaborators"
    To get an account on Chuchunco you join an existing project led by a USACH academic. Ask them for the **project code or invitation link**, create an SSH key ([instructions](conectarse.md#1-genera-tu-llave-ssh)), and fill in the form below, pasting **only your public key** (the `.pub` file). You will get an email to confirm your address; then the project lead approves you, and then we do. We will request a USACH VPN account for you, which you need to connect from outside the university.

## Antes de empezar

- **El código del proyecto o el enlace de invitación.** Pídeselo al académico/a responsable (*PI*) del proyecto. Si tu académico/a aún no tiene proyecto, puede [solicitar uno](solicitar-proyecto.md).
- **Una llave SSH.** El acceso con contraseña está deshabilitado. Genera tu llave siguiendo [Conectarse por SSH](conectarse.md#1-genera-tu-llave-ssh) y copia el contenido de tu **llave pública** (el archivo que termina en `.pub`) en el formulario.

!!! danger "Nunca envíes tu llave privada"
    La llave privada (`id_ed25519`, sin `.pub`) es como una contraseña: no sale de tu computador. En el formulario va solo la llave pública.

## Formulario

**{{ formulario-enlace: unirse }}**

{{ formulario: unirse }}

## ¿Qué pasa después?

1. Te llega un correo para **confirmar tu dirección**.
2. El académico/a responsable del proyecto **aprueba tu ingreso**.
3. **Nosotros** creamos tu cuenta y te avisamos por correo.

Tu nombre de usuario será la parte de tu correo USACH antes de la `@` (por ejemplo `nombre.apellido`). Antes de conectarte, lee las [reglas de uso](reglas.md).

**También si eres de la USACH:** para conectarte por VPN, necesitas tu propia cuenta VPN USACH. El acceso a Chuchunco se agrega a esa cuenta VPN cuando se crea tu cuenta en Chuchunco. Lo pedimos nosotros: no tienes que hacer nada para agregarlo. Ver [¿Desde dónde puedo conectarme?](conectarse.md).

## Usuarios externos

Si eres de otra institución, necesitas además una **cuenta VPN USACH** para conectarte desde fuera de la universidad. La solicitamos nosotros por ti cuando se aprueba tu ingreso. El acceso a Chuchunco se agrega a ella cuando se crea tu cuenta en Chuchunco.

## Cambiar tu llave o unirte a otro proyecto

Usa este mismo formulario para **cambiar tu llave SSH** o para **unirte a otro proyecto**. Tu cuenta sigue siendo la misma. El cambio de llave **reemplaza todas tus llaves** por la nueva: úsalo, por ejemplo, si crees que una llave pudo filtrarse.

Si solo quieres entrar también desde otro computador, no cambies tu llave: agrega una. Si ya entras desde algún computador, puedes agregarla tú mismo; si no, usa la opción **«Agregar una llave (otro computador)»** de este formulario, que **agrega** la llave nueva sin quitar las otras (como máximo 4 llaves por cuenta). Ver [Conectarte desde otro computador](conectarse.md#conectarte-desde-otro-computador).
