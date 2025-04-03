# Herramientas para mantener el Bot de facturas

En este wiki te mostraré las diferentes herramientas que utiliza el bot y que se pueden ejecutar de manera externa para garantizar el cumplimiento de las políticas de compras de Sulfoquímica.

### Post.py 
Es un script en Python que permite enviar las OC y ejecutar el flujo:

![image](https://github.com/user-attachments/assets/7a48f6e5-7685-48ff-87d9-1fd24ef5870e)

#### ¿Cómo forzamos la ejecución del flujo?

1. Debes ejecutar la herramienta que está en el escritorio:

   ![image](https://github.com/user-attachments/assets/17a83106-08c4-4899-9576-cea1471c5f7a)

2. Para ejecutarlo, sigue los pasos indicados en la aplicación de consola:

   ![image](https://github.com/user-attachments/assets/0c2ea7c2-958a-4c98-90fb-d4fbb6c93721)

3. Escoge la opción 1, luego escribe la OC que quieres procesar y presiona **Enter**. Se enviará automáticamente si todo está bien:

   ![image](https://github.com/user-attachments/assets/05fd72ec-8c98-4900-bbc5-08d802b38003)

### Consultas para verificar estados del bot

En la siguiente ubicación se encuentran los queries que permiten conocer el estado de cada email de factura:

```
C:\Users\usuario\OneDrive - SULFOQUIMICA\Documentos\Historico RPA Factura\Validaciones RPA Facturas.sql
```

```sql
/*--------------------------------------------------------
VALIDACIÓN DE REGISTROS TOTALES
----------------------------------------------------------
Esta consulta cuenta el número total de registros en la tabla 'Emails'.
Sirve para verificar la cantidad total de datos almacenados en la tabla.
*/
SELECT COUNT(*) AS total_registros FROM Emails;

/*--------------------------------------------------------
VALIDACIÓN DE SALDOS NO NULOS
----------------------------------------------------------
Esta consulta selecciona todos los registros en los que el campo 'ID' no es nulo.
Ayuda a asegurar que existen identificadores válidos en la tabla.
*/
SELECT * FROM Emails
WHERE ID IS NOT NULL;

/*--------------------------------------------------------
VALIDACIÓN DE SALDOS NULOS
----------------------------------------------------------
Esta consulta selecciona todos los registros en los que el campo 'SALDO' es nulo.
Es útil para identificar registros que no tienen un saldo asociado.
*/
SELECT * FROM Emails
WHERE SALDO IS NULL;

/*--------------------------------------------------------
VALIDACIÓN DE SI EL CONTENIDO DEL PDF TIENE OC
----------------------------------------------------------
Esta consulta busca registros en los que el campo 'CONTENIDO_PDF' contenga
un código de orden de compra (OC) con el formato 'OC-' seguido de '-2025'.
Sirve para verificar si el PDF contiene información sobre órdenes de compra del año 2025.
*/
SELECT *
FROM Emails
WHERE CONTENIDO_PDF LIKE '%OC-%' 
AND CONTENIDO_PDF LIKE '%-2025%';

/*--------------------------------------------------------
VALIDACIÓN DE SI EL CONTENIDO DEL PDF TIENE OC PARA EL AÑO ACTUAL
----------------------------------------------------------
Esta consulta busca registros en los que el campo 'CONTENIDO_PDF' contenga
un código de orden de compra (OC) con el formato 'OC-' seguido por el año actual.
Es útil para obtener información actualizada sobre órdenes de compra.
*/
SELECT FACTURA, OC, ID, TOTAL_OC, IVA_OC, SALDO, CONTENIDO_PDF, PDF
FROM Emails
WHERE CONTENIDO_PDF LIKE '%OC-%' 
AND CONTENIDO_PDF LIKE '%-' + CAST(YEAR(GETDATE()) AS VARCHAR) + '%';

/*--------------------------------------------------------
VALIDACIÓN DE SI LOS PDF TIENEN DATOS
----------------------------------------------------------
Esta consulta selecciona los registros donde el campo 'CONTENIDO_PDF' es nulo,
es decir, aquellos registros en los que el PDF no tiene información almacenada.
Sirve para identificar documentos sin contenido relevante.
*/
SELECT FACTURA, OC, ID, TOTAL_OC, IVA_OC 
FROM Emails
WHERE CONTENIDO_PDF IS NULL;

/*--------------------------------------------------------
MODIFICAR LAS OC DE MANERA MANUAL 
----------------------------------------------------------
Se debe modificar de manera manual cuando alguna OC está escrita incorrectamente y necesites
procesarla nuevamente.
*/
UPDATE Emails
SET OC = '?', ID = '?', TOTAL_OC = '?', IVA_OC = '?'
WHERE FACTURA = '?';



