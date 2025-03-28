**Facturas RPA** es una automatización diseñada para revisar los correos electrónicos que contienen facturas y analizar su contenido. El sistema verifica si los correos incluyen un archivo **PDF** y un archivo **.xml**. Este último es esencial, ya que certifica que se trata de una factura electrónica expedida por la DIAN.

![image](https://github.com/user-attachments/assets/43bedb4a-de49-4f04-88cb-75712473c50d)

## Flujo de trabajo

El proceso de **Facturas RPA** sigue un flujo con las siguientes entradas:

- **LogInput:** Indica el inicio del proceso. Se mantiene por defecto.
- **Test:** Debe estar en `false` por defecto, excepto cuando se realicen pruebas.
- **Paso 1:** Lectura de correos electrónicos.
- **Paso 2:** Descompresión de archivos adjuntos.
- **Paso 3:** Lectura del archivo XML.
- **Paso 4:** Búsqueda de la Orden de Compra (OC) en el PDF.
- **Paso 6:** Actualización de la Orden de Compra (OC).
- **Paso 0.5:** Ejecución inicial de la automatización.
- **Revisión de histórico:** Se realiza al final del proceso y almacena un respaldo de la ejecución.

Cada paso tiene un valor predeterminado (`true` o `false`).

- Si un paso está configurado como `true`, se ejecutará.
- Si está en `false`, se omitirá.

Esto permite personalizar la ejecución. Por ejemplo, si solo se desea ejecutar del **Paso 1 al Paso 2**, basta con configurar la entrada manualmente.

Además, la variable **"Entorno Email"** define la carpeta de correos electrónicos a procesar.

