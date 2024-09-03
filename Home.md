# Curso de Aplicaciones Móviles


## **Instalación de Flutter**

Desarrolle los pasos descritos a continuación para llevar a cabo la instalación de Flutter.

1. Ingresar a la pagina oficial de Flutter https://flutter.dev/
2. Nos ubicamos en la opción **<get started>**
![image](https://github.com/user-attachments/assets/a576f9e8-a9cf-47e2-93de-3cbe998ab670)
3. Estando sobre esta pagina realizamos la siguiente navegación **windows/Android**
4. Buscamos la opción **Install the Flutter SDK** y seleccionamos la opción [Download and install](https://docs.flutter.dev/get-started/install/windows/mobile#161-tab-panel)
5. Realizamos clic sobre **flutter_windows_3.24.1-stable.zip**
6. Descomprimimos el zip descargado
7. Copiamos la carpeta de Flutter en una ubicación accesible del sistema Ejemplo Disco C
8. Configuración de las variables de entorno
   8.1. Sobre las variables de entorno del sistemas ubicamos **Path** y damos clic en **[editar]**
   8.2. Sobre la pantalla generada realizamos clic en **[nuevo]** y sobre allí podemos la ubicación de la carpeta _bin_  de flutter, como se identifica a  
        continuación

   ![image](https://github.com/user-attachments/assets/83d49ad5-66b2-445c-8137-01ca75abac25)
9. Abrimos un PowerShell o CMD y digitamos la palabra flutter, si la variable de entorno esta bien configurada deberíamos tener una pantalla como se 
   muestra a continuación
   
   
   ![image](https://github.com/user-attachments/assets/5e69892b-adcf-4f02-9392-dd05a20da33d)

10. Verificamos que componente nos hace falta instalar, para ello sobre la consola de PowerShell digitamos flutter doctor
    
     ![image](https://github.com/user-attachments/assets/def1bb0f-0a85-4b76-af72-6edc10c45506)

### 11. Instalación de Android 
      11.1. Descargamos Android https://developer.android.com/studio?hl=es-419
      11.2. Una vez descargado lo ejecutamos, la instalación es normal [Damos clic en Next hasta instalar]
      11.3. Al ejecutarse Android Studio pregunta si desea enviar o no las estadísticas (Selección Libre) 
      
![image](https://github.com/user-attachments/assets/bb0d5e80-9ae3-4475-87f2-58ff2d4acac0)
 
      11.4. Realizamos clic en Next
![image](https://github.com/user-attachments/assets/afc7820c-7523-4631-8488-e1190cc317ed)

      11.5. Luego seleccionamos la configuración Standard y clic en **[Next]**
      11.6. En la siguiente pantalla clic en **[Next]**
      11.7. Seleccionamos cada una de las licencias y le damos Accept, debe queda como se la siguiente imagen

![image](https://github.com/user-attachments/assets/c5748ab4-4ec6-4094-97bb-257084c8bd0f)

      11.8. Configuramos el Emulador, para ello clic en **[More Actions]** y **[Virtual Device Manager]**
![image](https://github.com/user-attachments/assets/5a639285-4e2c-4fac-842f-5094e49374c0)

      11.9. Le damos correr al que aparezca como defecto (esperamos a que el Emulador inicie)
![image](https://github.com/user-attachments/assets/4e00d64e-87f3-444a-9208-a217d0c9f80d)

      11.10. Configuraciones Adicionales, realizamos clic en **[More Actions]** y **[SDK Manager]**
![image](https://github.com/user-attachments/assets/e962ae91-cbbd-4b4b-85e6-52701cdcd6d8)

      11.11. Sobre la pantalla realizamos clic sobre la opción **[x] Show Package Details** y verificamos si estan seleccionados los siguientes items
![image](https://github.com/user-attachments/assets/b3cba6d5-b698-4a71-ad17-4ff51478cd82)

      11.12. Realizamos clic en **[Apply]** y luego en OK
      11.13. Luego seleccionamos la pestaña [SDK Tools] y seleccionamos la opción que se muestra a continuación
![image](https://github.com/user-attachments/assets/b7ecc179-11e9-4f88-bb87-0d3ad14191f1)

      11.14. Realizamos clic en **[Apply]** y luego en OK
      11.15. Ahora instalamos el plugins e instalamos el plugin de Flutter
![image](https://github.com/user-attachments/assets/ee59f967-d9b5-4c1d-8e35-ea24d324d942)

 12. Verificamos la instalación de los componentes para ello sobre PowerShell copiamos flutter doctor
![image](https://github.com/user-attachments/assets/f77c4706-8e63-4cda-8e89-d6910d266785)

 13. Copiamos la siguiente linea flutter doctor --android-licenses y aceptamos todos las licencias.
 14. Corremos nuevamente la flutter doctor y verificamos que todos los componentes están bien instalados
![image](https://github.com/user-attachments/assets/55516f3b-58ae-497f-acce-bd0c30e651c7)














