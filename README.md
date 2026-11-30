# RunPlanner · Conectar Garmin

Mini app de Telegram con la que cada miembro del grupo de RunPlanner conecta su cuenta de Garmin.

- El formulario cifra el correo y la contraseña **en el teléfono** con la clave pública del bot (`public.pem`,
  RSA-OAEP con SHA-256, Web Crypto) y se los entrega al bot por Telegram (`sendData`). No los envía a ningún otro sitio.
- Solo el bot puede descifrarlos. Usa la contraseña una vez para iniciar sesión en Garmin y no la guarda.

Esta página se publica desde `connect/` del proyecto RunPlanner. No contiene secretos.
