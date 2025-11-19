## Documentación Programa de Cumpleaños

Desplegar Cambios a Servidor

### 1\. Conectarse al servidor

      En servidor UBUNTU debes ingresar el nombre de usuario y credenciales de acceso.

### 2\. Navegar al directorio

      Una vez ingresado al servidor, debes dirigirte a la ubicación del  repositorio, la ruta es:`

```sh
 cd /home/cumpleannos-junji 
```

### 3\. Descargar cambios de Github**

     Ingresado a la ruta, se debe descargar las modificaciones que se han realzado en Github.
   
```sh 
git pull origin main
```


### 4\. Reiniciar y Levantar el sistema

    Descargado las actualizaciones, se procede a reiniciar el programa:

```sh
# a. Iniciar el entorno virtual
venv\Scripts\activate
```

```sh
# b. Navega a la carpeta del programa
cd /home/cumpleannos-junji 
```

```sh
# c. Levantar el sistema 
python3 main.py
```

