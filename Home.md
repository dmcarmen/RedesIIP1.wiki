# Práctica 1 - Servidor Web
Iris Álvarez y Carmen Díez

## Índice
  * [Introducción](#introducción)
  * [Organización](#organización)
    + [Librerías](#librerías)
      - [Sockets](#sockets)
      - [Pool](#pool)
      - [PicoHTTPParser](#picohttpparser)
    + [Ficheros fuente](#ficheros-fuente)
      - [HTTP](#http)
  * [Desarrollo técnico](#desarrollo-técnico)
    + [Tipo de servidor](#tipo-de-servidor)
    + [Verbos soportados](#verbos-soportados)
    + [Configuración del servidor](#configuración-del-servidor)
    + [Ejecución de scripts](#ejecución-de-scripts)
      - [Scripts de prueba](#scripts-de-prueba)
  * [Conclusiones](#conclusiones)
    + [Conclusiones técnicas](#conclusiones-técnicas)
    + [Conclusiones personales](#conclusiones-personales)

## Introducción
En este repositorio desarrollamos un servidor web que como un proceso daemon y cuenta con una pool de threads para aceptar las conexiones de clientes. Soporta los métodos GET, POST y OPTIONS; bastantes extensiones y las cabeceras y respuestas más usadas. Permite además correr scripts.

El resto de la documentación se estructura de la siguiente manera. Primero hablamos de cómo hemos estructurado el código, luego detallamos el desarrollo técnico y por último, exponemos nuestra conclusiones.

## Organización
Hemos dividido el proyecto en librerías, fuentes e includes. 

| Directorio | Contenido |
| ------ | ------ |
| includes | Ficheros .h |
| src | Ficheros fuente |
| srclib | Ficheros fuente de las librerías |
| www | Página web de ejemplo del moodle [zip](https://moodle.uam.es/mod/resource/view.php?id=1318802). Habría que añadir a **www/** la carpeta **/media** |

### Librerías

#### Sockets
Librería con las funciones básicas de apertura y cierre de sockets y de conexiones. Tenemos una función para iniciar el socket del servidor y otra que maneja aceptar conexiones. Esta última función la llaman los threads para aceptar conexiones. Lo hemos separado en una librería ya que son funciones que se podrían usar para otro proyecto.

#### Pool
Librería que se encarga de crear, liberar y del funcionamiento de los hilos del pool. Hemos decidido usar una [pool estática de hilos](#tipo-de-servidor). Hay un función que ejecutan todos lo threads. En ella se llama a la función para aceptar conexiones de la librería sockets y a la función para procesar peticiones del fichero fuente http. Hemos decidido separarlo en una librería porque su funcionamiento es bastante general (exceptuando la función que corre cada hilo que sí llama a funciones externas).

#### PicoHTTPParser
Librería que se encarga del parseo de peticiones HTTP. Toda la información [aquí](https://github.com/h2o/picohttpparser).

### Ficheros fuente

#### HTTP
Módulo que se encarga de procesar las peticiones HTTP y enviar las respuestas correspondientes. Explicamos su funcionalidad en [verbos soportados](#verbos-soportados).

## Desarrollo técnico
### Tipo de servidor
Al decidir el tipo de servidor, hemos hecho un balance entre complejidad y rendimiento. Decidimos implementar una pool estática de threads. Opciones como un servidor concurrente simple, crear un thread por petición o utilizar varios procesos eran poco eficientes. Una pool de threads dinámica sería más eficiente pero añade más complejidad. Es una posible mejora a realizar en el futuro.

El proceso lo demonizamos mediante un archivo **.service** en la carpeta **/etc/systemd/system**. Lo hacemos de esta manera porque el rendimiento es mayor y el método es el más actualizado. La información de cómo va la ejecución se encuentra en el System Log.

Se bloquea la señal SIGTERM y se maneja la señal SIGUSR1. El hilo principal espera la llegada de SIGTERM mediante la llamada `pthread_sigsuspend(old_mask)`. Esta llamada es más óptima que emplear un `while(1)`, que malgasta recursos.

Al liberar los recursos, cambia el valor de una de las variables de la estructura (stop) para que los hilos terminen de procesar la petición actual y se salgan del bucle. Después, les envía SIGUSR1, por si estuvieran bloqueados en `accept` o en `recv` y espera a que terminen mediante `pthread_join`.

### Verbos soportados
El servidor soporta los métodos GET, POST y OPTIONS.

Las posibles respuestas son:

| Código | Descripción |
| ------ | ------ |
| 200 OK | Respuesta estándar para peticiones correctas. |
| 204 NO CONTENT | La respuesta solo tiene cabecera. | 
| 400 BAD REQUEST | El servidor no puede o no debe procesar la solicitud. | 
| 404 NOT FOUND | Recurso no encontrado. | 
| 500 INTERNAL SERVER ERROR | Situación de error ajena a la naturaleza del servidor web. | 
| 501 NOT IMPLEMENT | El servidor no soporta alguna funcionalidad necesaria para responder a la solicitud. |

Las cabeceras soportadas son:

| Nombre de la cabecera | Significado |
| ------ | ------ |
| Date | Fecha actual en el formato RFC2616. |
| Server | Nombre y versión del servidor. |
| Last-Modified | Fecha de última modificación del recurso solicitado. |
| Content-Length | Longitud del recurso solicitado en bytes. |
| Content-Type | Tipo de contenido del recurso solicitado. |
| Connection | Controla si la conexión se mantiene activa. |

El servidor envía siempre entre las cabeceras "Connection: keep-alive" para mantener la conexión con el cliente. Si le llega un "Connection: close" termina la conexión.

Respecto a las extensiones, hemos creado una estructura para comprobar de qué extensión se trata:

```c
struct extension {
  char * ext;
  char * tipo;
};
```

Definimos cuántas extensiones tenemos en total para comprobar a cuál se corresponde. Las extensiones que soportamos son:

```c
#define NUM_EXTENSIONS 17
extension extensions[] = {
  {"txt","text/plain"},
  {"html","text/html"},
  {"htm","text/html"},
  {"gif","image/gif"},
  {"png","image/png"},
  {"jpeg","image/jpeg"},
  {"jpg","image/jpg"},
  {"ico","image/x-icon"},
  {"mpeg","video/mpeg"},
  {"mpg","video/mpeg"},
  {"mp4","video/mp4"},
  {"doc","application/msword"},
  {"docx","application/msword"},
  {"pdf","application/pdf"},
  {"zip","application/zip"},
  {"py","script"},
  {"php","script"}
};
```

### Configuración del servidor
Incluimos un fichero de configuración llamado **server.conf** situado en el directorio principal. 
Las opciones de configuración son las siguientes:

- **server_root**: ruta relativa al directorio que contiene los ficheros y recursos del servidor Web. Este se concatena al path que se le pase en la petición.
- **max_clienst**: número máximo de clientes que el servidor podrá atender simultáneamente. Llegado este número, el servidor simplemente no aceptará más conexiones.
- **listen_port**: puerto en el que el servidor debe recibir las conexiones entrantes.
- **server_signature**: cadena que será devuelta en cada cabecera `ServerName` posterior.
- **num_threads**: número de threads de la pool estática que se correrán a la vez.

Para parsear este fichero usamos la librería [libconfuse](https://github.com/martinh/libconfuse).

### Ejecución de scripts
Incluimos soporte para ejecutar scripts en Python y PHP. 
Por cada petición a estos programas leemos los argumentos de la URL o del cuerpo  de la petición, en función de si es una petición GET o POST, respectivamente. Después ejecutamos localmente el script con el intérprete adecuado (python o php), pasándole  los argumentos recibidos en su entrada estándar. Para esto usamos una pipe de lectura (con la llamada `popen`) y le pasamos las variables al programa usando `echo` para que lleguen desde la entrada estándar. Después, mostramos la respuesta. Solo ejecutamos estos scripts si reciben variables, si no se muestra el propio código.

Además, hemos añadido una función, `clean_vars`, para limpiar las variables que nos pasen para no tener que hacerlo en los propios scripts de prueba que hemos preparado. Así, por ejemplo, si recibimos la siguiente petición:
```
GET /scripts/backend.py?var1=abcd&var2=efgh&var3=ij
```
Nuestros scripts recibirán directamente:
```
abcd efgh ij
```
Siempre podríamos no usar esta función si queremos que los scripts reciban también el nombre de cada variable. 

#### Scripts de prueba
Para probar el la ejecución de scripts hemos usado los scripts de la página web de ejemplo además de 2 scripts de Python como los pedidos:

- Un script que recibe una petición GET con un  argumento que guarde el nombre de un usuario, y responda con la cadena "Hello <\<nombre\>>". 
- Reciba un petición POST con argumentos que guarden temperaturas en grados Celsius, y devuelve las temperaturas correspondientes en Farenheit.

Hemos añadido dos botones en **index.html** para probarlos rápidamente. Todos los scripts se encuentran en la [carpeta de scripts](../../tree/master/www%2Fscripts). 

## Conclusiones
### Conclusiones técnicas
El servidor cumple con la funcionalidad básica de un servidor web con un rendimiento bueno. La pool estática de threads tiene un buen rendimiento y las solicitudes y respuestas más comunes son soportadas por el servidor. Como el código está debidamente separado, se puede mejorar una parte del servidor sin afectar al resto. Por ejemplo, se podría desarrollar la pool dinámica mientras se desarrollan más métodos en la parte del parser. El código del parser se puede mejorar fácilmente añadiendo métodos, códigos de error o extesiones.

### Conclusiones personales
Ha sido interesante desarrollar la práctica. Nos ha ayudado a abordar bastantes temas: el uso de sockets, el uso de señales, la preparación del pool de hilos, procesos demonio, el parseo y el funcionamiento general de HTTP y CGI. Por lo que creemos que hemos aprendido bastante desarrollándola.