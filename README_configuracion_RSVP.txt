CONFIGURACIÓN RÁPIDA DEL RSVP DIRECTO A GOOGLE SHEETS

1) Sube el archivo plantilla_rsvp_directo.xlsx a Google Drive y ábrelo con Google Sheets
   o crea una hoja nueva llamada RSVP con estos encabezados:
   Fecha y hora | Nombre completo | ¿Asistirá? | Número de invitados | Teléfono | Mensaje

2) En esa hoja abre Extensiones > Apps Script

3) Borra lo que aparezca y pega el contenido del archivo google_apps_script_rsvp.gs

4) Haz clic en Deploy > New deployment > Web app
   - Execute as: Me
   - Who has access: Anyone

5) Copia la URL del Web App

6) Abre el archivo invitacion_miriam_josue_viva.html y busca esta línea:
   const APPS_SCRIPT_URL = '';

7) Pega tu URL entre las comillas, por ejemplo:
   const APPS_SCRIPT_URL = 'https://script.google.com/macros/s/XXXX/exec';

8) Guarda el HTML. Desde ese momento, cada RSVP enviado entrará directo a tu hoja.

NOTA SOBRE LA MÚSICA
La música está configurada para iniciar al presionar “Abrir invitación”.
Eso permite que empiece junto con la animación en la mayoría de navegadores móviles.

NOTA SOBRE EXCEL
Un archivo HTML no puede escribir directo a un archivo .xlsx guardado en tu teléfono o computadora.
Para que funcione “directo al Excel”, se usa una hoja online de Google Sheets, que se comporta como tu Excel de respuestas en vivo.
