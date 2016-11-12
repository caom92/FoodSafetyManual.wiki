Si al intentar usar PHPMailer, obtubiste el error cURL 60 como respuesta, esto es lo que debes hacer:

1. Descarga el archivo de aquí: https://curl.haxx.se/ca/cacert.pem

2. Copia el archivo en alguna parte del servidor

3. Abre el archivo de configuración de PHP y busca las variables openssl.cafile y curl.cainfo y escribe en ellas la dirección donde se encuentra el archivo de certificado

4. Reinicia PHP

Más info. aquí: https://github.com/PHPMailer/PHPMailer/wiki/Troubleshooting
