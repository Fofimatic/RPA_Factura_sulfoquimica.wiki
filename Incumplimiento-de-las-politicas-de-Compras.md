## Ejecución manual por incumplimiento de políticas

En cumplimiento de la política de compra, se establece que cuando el proveedor suministra y envía la OC, debe copiar en las observaciones de la factura electrónica la OC tal cual como se suministra mediante el email, de la siguiente forma:

En caso de que el proveedor copie la OC de manera incorrecta, el bot no podrá ejecutarse correctamente para validar la información. Para manejar este tipo de casuística, se pueden seguir los siguientes pasos:

### 1. Abrir SQL Server y ejecutar el siguiente script:

```sql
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
```

Este script mostrará la siguiente información:

![image](https://github.com/user-attachments/assets/e98c26fe-7fac-4b41-9bf0-933e7f96a8cf)

### 2. Validar la casuística

Por ejemplo, en la factura **FMED665055**, el proveedor escribió mal la OC en la representación gráfica del PDF, como se muestra en el siguiente ejemplo:

![image](https://github.com/user-attachments/assets/41aaf5e4-fdcb-4c8e-8b92-a330858b3891)

El proveedor escribió la OC de manera incorrecta: **OC-90248129**, cuando la forma correcta es **OC-90248129-2024**.

### 3. Modificar manualmente la OC en la base de datos

Ejecutar el siguiente script para modificar la OC manualmente:

```sql
UPDATE Emails
SET OC = '', ID =  '', TOTAL_OC = '', IVA_OC = ''
WHERE FACTURA = '';
```

Debe consultar los datos de la OC en la lista de SharePoint **OC**:

![image](https://github.com/user-attachments/assets/31068da7-d914-4436-bc15-9d7db04c6855)

De esta manera, el script debe ejecutarse para corregir manualmente los datos:

```sql
UPDATE Emails
SET OC = 'OC-90248129-2024', ID = '1086', TOTAL_OC = '269,340.00', IVA_OC = '320,514.60'
WHERE FACTURA = 'FMED665055';
```

### 4. Ejecutar el bot

Después de modificar los datos manualmente, debes ejecutar el bot de la siguiente manera:

![image](https://github.com/user-attachments/assets/6d3becad-1dbf-4a08-bb75-24ca5fc6da26)

Es necesario iniciar la ejecución del bot desde el paso **5**, y luego analizar los siguientes resultados:

![image](https://github.com/user-attachments/assets/f6be9140-3b54-4cec-8e40-2d0fdfc49ec7)

### 5. Notificar al comprador

Después de validar que la OC se envió con éxito, se debe escribir un correo al comprador para que notifique a su proveedor que, en futuras compras, debe apegarse a las políticas de compra. El formato del correo es el siguiente:

```
Asunto: Seguimiento a Factura y Cumplimiento de Políticas de Compra - [escribir OC]

Buenos días, [nombre del comprador],

Te informo que la factura asociada a la orden de compra [escribir OC] no ha podido ser procesada, ya que el proveedor no cumplió con las políticas de compras establecidas.

Es fundamental que la OC sea copiada exactamente como se suministra. Para ilustrarlo, adjunto una imagen con el formato correcto, así como la versión incorrecta enviada por el proveedor. Es importante capacitar a los proveedores para que cumplan con las políticas de compra y eviten inconvenientes en el proceso.

Para futuras ocasiones, te agradecería hacer seguimiento al proveedor para garantizar que la OC sea registrada correctamente y que se cumplan las políticas de compra en su totalidad. Esto nos permitirá automatizar y aprobar la factura sin contratiempos.

Agradezco de antemano tu atención y apoyo en este proceso. Quedo atento a cualquier inquietud.

Adjuntos:
📎 Imagen con el formato correcto
📎 Ejemplo de la versión incorrecta enviada por el proveedor

Saludos,
[Tu Nombre]
```

Ejemplo:

![image](https://github.com/user-attachments/assets/758112c8-7a95-4496-bf31-50e4e011da90)
