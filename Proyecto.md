Proyecto

**Descripción del proyecto:**

El objetivo del proyecto es poder poner el practica todo el conocimiento del curso.

En el proyecto realizamos y utilizamos servicios RESTfull y el framework Spring los cuales nos sirvieron para poder darle solución al problema planteado.

El proyecto esta hecho en Eclipse IDE, utilizando el lenguaje java y Maven, en el curso estuvimos utilizando esta gran herramienta en la cual estamos trabajando, que es Github en cual nosotros pudimos trabajar con repositorios, y poder tener el control de las versiones de nuestro proyecto. 

La etapa de este proyecto es la versión final la cual esperamos que este correctamente, las clases que creamos en el proyecto fueron para poder tener un funcionamiento completo en el software

El software es una aplicación web la cual funciona con un servidor si no, no podremos correr el software de la manera correcta 

**Requerimientos:**
* Eclipse IDE
* Maven
* Java JDK
* Git
* Cuenta en GitHub.com
* Framework Spring
* Apache tomcat
* Patron MVC
* Servicios REST

**Código creado en el proyecto**
* Recurso file funcional
* Recurso directory funcional
* Recurso notify funcional
* Recurso user funcional

**Clases**

**FileRest:**
El recurso file se encargará de descargar y borrar archivos especificados en el parámetro de solicitud path y subir archivos con los parámetros file de tipo MultipartFile; name para el nombre y dir para el directorio objetivo.

* Metodos contenidos:

     * ShowOptions: Ayuda a los métodos Http para ser agregados al response Header llamado Allow sus recursos serán manejados por el modelo OptionsDoc parte del paquete utm.model, que ha sido anotado por @XmlRootElement y tiene como único atributo un HashMap<HttpMethod, String>, donde será almacenada la relación método-descripción.

     * downloadFile: Muestra errores en caso de que el archivo descargado no exista de acuerdo al tipo de contenido solicitado. Para hacer esto, se debe crear una clase en el paquete utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades de RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya habría sido implementado en el paquete utm.rest.exception.

Descarga los archivos por medio del método implementado en FileServiceImpl.getFile y el regreso de la vista DownloadView, parte del paquete utm.view.

      * deleteFile:  Muestra errores en caso de que el archivo a borrar no exista de acuerdo al contenido solicitado. Para hacer esto, se debe crear una clase en el paquete utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades de RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya habría sido implementado en el paquete utm.rest.exception.

Ayuda a poder borrar los archivos de nuestra elección por medio del método implementado en FileServiceImpl.delete y el regreso del String, que contiene el nombre del archivo borrado y el HTTP response status ACCEPTED.
    
      * uploadFile: Si el archivo que estamos subiendo es un archivo vacío debe enviarse un ResponseEntity con Status BAD_REQUEST. Al Subir el archivo por medio del método implementado en FileServiceImpl.uploadFile y regresar un ResponseEntity con status CREATED y el link del nuevo recurso en el Header Location.


**DirectoryRest:**
El recurso directory se encargará de listar el contenido de un directorio especificado en el parámetro dir.

* Metodos contenidos:
    
    * ShowOptions: Ayuda a los métodos Http para ser agregados al response Header llamado Allow sus recursos serán manejados por el modelo OptionsDoc parte del paquete utm.model, que ha sido anotado por @XmlRootElement y tiene como único atributo un HashMap<HttpMethod, String>, donde será almacenada la relación método-descripción.

    * getFileJSON:  Si el directorio no existe, debe mostrarse un error 404 al usuario en su representación, de acuerdo al tipo de contenido solicitado (XML o JSON). Para hacer esto, se debe crear una clase en el paquete utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades de RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya habría sido implementado en el paqute utm.rest.exception.
Cuando el directorio sea válido, la lista de archivos se debe realizar al invocar método fileService.walkDir del servicio FileService y cada uno de los archivos leídos se extraerá la información necesaria para crear una lista de tiempo utm.model.File, el cual implementa la interfaz Serializable.

    * getFileXML:Si el directorio no existe, debe mostrarse un error 404 al usuario en su representación de acuerdo al tipo de contenido solicitado (XML o JSON). Para hacer esto, se debe crear una clase en el paquete utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades de RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya habría sido implementado en el paqute utm.rest.exception. 
Cuando el directorio sea válido, la lista de archivos se debe realizar al invocar método fileService.walkDir del servicio FileService y cada uno de los archivos leídos se extraerá la información necesaria para crear una lista de tiempo utm.model.File, el cual implementa la interfaz Serializable.

**NotificationRest**
El recurso notify se encargará enviar y listar el registro de notificaciones.

* Metodos contenidos:
   * ShowOptions: Ayuda a los métodos Http para ser agregados al response Header llamado Allow sus recursos serán manejados por el modelo OptionsDoc parte del paquete utm.model, que ha sido anotado por @XmlRootElement y tiene como único atributo un HashMap<HttpMethod, String>, donde será almacenada la relación método-descripción.

   * getNotificacionJSON:Responderá al método HTTP GET del recurso notify con tipo de contenido text/json y
application/json y se encargará de listar las notificaciones registradas si existen al invocar el servicio notificationService.getNofitications. Este método retorna una lista de objetos utm.model.Notification el cual implementa la interfaz Serializable, es anotada por @XmlRootElement, este método tiene constructores sobrecargados 
Los tres constuctores incializan la variable messageId con el método randomUUID().toString() disponible en la clase java.util.UUID.

   * getNotificacionXML: Responderá al método HTTP GET del recurso notify con tipo de contenido text/xml y
application/xml y se encargará de listar las notificaciones registradas si existen al invocar el servicio notificationService.getNofitications, este método retorna una lista de objetos utm.model.Notification, el cual implementa la interfaz Serializable.
   
   * Notify: Responderá al método HTTP POST del recurso notify con cuatro parámetros de la solicitud subject,
message, to y cc, quien tomará estos elementos y los pasará al método notificationService.notify de tal forma que toAddress y ccAddress siendo de tipo String se conviertan a lista al dividirlo tomando en cuenta el carácter;(punto y coma). Como referencia, tome en cuenta el método asList de la clase Array y split de la clase String.
El response entity se generará sin cuerpo y con el estado ACCEPTED si no existió alguna excepción.

**UserRest**
El recurso user se encargará de crear, listar, borrar usuarios en una base de datos simulada en un HashMap. Esta clase fue creada anteriormente  la cual tiene varios métodos ya cargados en la clase 

**IndexRest**
El recurso index se encargará listar los recursos disponibles en el API.

Tomando en cuenta que la base de la evidencia ya contiene este elemento, sólo se agregarán los recursos: file, directory y notify.


