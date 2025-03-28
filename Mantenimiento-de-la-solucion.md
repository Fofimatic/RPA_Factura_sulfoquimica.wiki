El mantenimiento de la solución es un proceso sencillo que consta de los siguientes pasos:

1. **Consultar los logs de ejecución**
    
    Para verificar cómo finalizó la ejecución, puedes acceder a los logs del sistema, donde se muestra el proceso paso a paso.
    
    **Enlace de acceso:**
    
    http://181.143.103.66/RPA/Facturas
    
2. **Visualización y filtrado de logs**
    
    Una vez dentro, podrás visualizar los registros y filtrarlos por fechas para encontrar ejecuciones específicas.
    
3. **Acceso a los últimos registros**
    
    Si deseas revisar los registros más recientes, puedes desplazarte hasta el final de la lista o presionar la tecla “fin” para acceder rápidamente a las últimas ejecuciones.
    

A continuación, se muestra un ejemplo en la siguiente imagen:

![image](https://github.com/user-attachments/assets/2a163cea-82c8-4f57-985f-f4efd855cfba)


## 

## Históricos

Al finalizar la ejecución del proceso, se generará un **repositorio de facturas procesadas**. Este repositorio almacenará un historial de todas las facturas que fueron ejecutadas.

### **Ubicación del repositorio:**

📂 `C:\Users\usuario\OneDrive - SULFOQUIMICA\Documentos\Historico RPA Factura\Historicos facturas`

Los registros se guardarán en un archivo **CSV**, el cual contendrá exclusivamente los detalles de las facturas procesadas. Una vez almacenadas en este archivo, las facturas serán eliminadas de la base de datos para optimizar el almacenamiento.
![image](https://github.com/user-attachments/assets/30d45e5b-eb62-4f93-9db3-19b16058a480)


Cuando abras uno de los archivos, deberás verificar la **fecha**, ya que estará concatenada en el nombre del archivo siguiendo este formato:

📌 **Históricos_Fecha_Hora_de_Ejecución.csv**

Esta estructura garantiza que los archivos se almacenen en orden cronológico. Para consultar los datos más recientes, simplemente abre el archivo más reciente y verifica:

- **Las facturas encontradas**
- **Las facturas procesadas**

Esto te permitirá llevar un control preciso de cada ejecución.