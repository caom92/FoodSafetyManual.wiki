# Organización del Código Fuente

El código fuente del proyecto está estructurado en una jerarquía de carpetas que categorizan los archivos según su función. Esta jerarquía se explica a detalle a continuación.

* _source_: esta carpeta contiene el código fuente tanto del frontend como del backend del sistema
    * _client_: esta carpeta contiene el código fuente del frontend del sistema
        * _administrator_: esta carpeta contiene el código fuente que define el funcionamiento de las páginas con las que los usuarios con rol de administrador interactúan
            * _controllers_: esta carpeta contiene el código JavaScript de las páginas con las cuáles interactúan los usuarios cuyo rol corresponde con aquél que está especificado en el nombre de la carpeta padre que la contiene 
            * _layouts_: esta carpeta contiene el código HTML de las páginas con las cuáles interactúan los usuarios cuyo rol corresponde con aquél que está especificado en el nombre de la carpeta padre que la contiene
        * _common_: esta carpeta contiene el código fuente que define el funcionamiento de las páginas con las que todos los usuarios, sin importar el rol que tienen asignado, interactúan
            * _controllers_
            * _layouts_
            * _scripts_: esta carpeta contiene el código JavaScript que puede reciclarse en otros archivos JavaScript dispersos en el código fuente del sistema
                * _logs_: esta carpeta contiene el código JavaScript que define el funcionamiento de las páginas de captura de las bitácoras para todos los usuarios, sin importar el rol que tienen asignado
        * _supervisor_: esta carpeta contiene el código fuente que define el funcionamiento de las páginas con las que los usuarios con rol de supervisor interactúan.
            * _controllers_
            * _layouts_
            * _scripts_
                * _inventory_: esta carpeta contiene el código JavaScript que define el funcionamiento de las páginas de inventario de las bitácoras para todos los usuarios, sin importar el rol que tienen asignado
    * _server_: esta carpeta contiene el código fuente del backend del sistema 
        * _config_: esta carpeta contiene los archivos de configuración del backend
        * _dao_: esta carpeta contiene el código fuente que define las interfaces para interactuar con las tablas de la base de datos
        * _report_: esta carpeta contiene el código fuente del programa que genera los reportes PDF
        * _services_: esta carpeta contiene el código fuente de los servicios que el backend ofrece para cada aspecto del sistema
            * _account_: esta carpeta contiene el código fuente de los servicios relacionados al manejo de las cuentas de usuario
            * _authorizations_: esta carpeta contiene el código fuente de los servicios relacionados a la autorización de bitácoras capturadas
            * _contact_: esta carpeta contiene el código fuente de los servicios relacionados a la información de contacto de los proveedores y los clientes
            * _footers_: esta carpeta contiene el código fuente de los servicios relacionados con los pies de página de los reportes de las bitácoras
            * _programs_: esta carpeta contiene el código fuente de los servicios relacionados con los programas de bitácoras del sistema
            * _server_: esta carpeta contiene el código fuente de los servicios que permiten conocer el estado del servidor
            * _session_: esta carpeta contiene el código fuente de los servicios relacionados con el manejo de sesión de usuario
            * _signatures_: esta carpeta contiene el código fuente de los servicios relacionados con las firmas de los supervisores
            * _zone_: esta carpeta contiene el código fuente de los servicios relacionados con las zonas de la empresa
* _external_: contiene el código fuente de todos los APIs de los cuales depende el código fuente de éste proyecto
* _data_: contiene archivos de datos que son leídos, utilizados o almacenados por el sistema
    * _documents_: esta carpeta contiene archivos PDF, principalmente, que son utilizados por el sistema
    * _files_: esta carpeta contiene archivos que contienen información leída por el código del frontend del sistema, como archivos JSON o XML, por ejemplo
    * _images_: esta carpeta contiene archivos de imágenes que son utilizados por el sistema
    * _logos_: esta carpeta contiene archivos de imágenes de los logos de cada zona de la empresa
    * _signatures_: esta carpeta contiene archivos de imágenes de las firmas de los supervisores registrados en el sistema
    * _stylesheets_: esta carpeta contiene el código CSS del frontend del sistema 

Adicional a estas carpetas, la carpeta `source/server/services/` contiene 1 carpeta por cada programa, dentro de las cuales se encuentra 1 carpeta por cada módulo que contiene así mismo 1 carpeta por cada bitácora que almacena los serivicios relacionados con ésa bitácora. De igual manera, la carpeta `data/documents/manuals/` contiene 1 carpeta por cada programa, que a su vez contiene 1 carpeta por cada módulo, que contiene 1 carpeta por cada bitácora y, finalmente, cada una de ellas contiene 1 carpeta por cada zona y dentro cada carpeta almacena el archivo PDF que contiene el manual de uso para cada bitácora. 