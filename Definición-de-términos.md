# Definición de Términos 

A continuación se describen una serie de términos usados comúnmente según las reglas del negocio bajo las cuales se desarrolló este proyecto.

* **Zona**: localidad física de producción de la empresa; cada zona está en un lugar diferente y puede tener su propio nombre y logo, como si se tratara de una empresa diferente
* **Programa**: programa de certificación que contiene una serie de bitácoras a llenar agrupadas en módulos
* **Módulo**: contenedor para bitácoras dentro de un programa
* **Bitácora**: documento donde se registran ciertas actividades de la empresa en un departamento determinado para una actividad productiva determinada
* **Reporte**: documento que contiene toda la información capturada por una bitácora particular dentro de un intervalo de tiempo determinado
* **Manual**: documento que describe el procedimiento de llenado de una bitácora específica
* **Inventario**: sistema de control que permite registrar objetos que son necesarios para llenar una bitácora; puede ser realmente cualquier cosa, desde cosas materiales y tangibles, como productos, clientes, proveedores, herramientas, etc., hasta cosas abstractas o intangibles, como preguntas, horarios, fechas, etc. Cualquier cosa que sea necesaria para llenar una bitácora y que varía de situación en situación, requiriendo así un tipo de registro y control por parte del usuario
* **Autorizaciones**: proceso donde un usuario con rol de supervisor revisa una bitácora capturada por alguno de los usuarios con rol de empleado que están bajo su cargo, edita dicha bitácora y la guarda (autoriza) o borra (rechaza)

## Roles de Usuario

El sistema contiene 5 roles de usuarios diferentes con el fin de controlar las actividades que cada usuario puede llevar a cabo en el sistema. Estos roles son los siguientes:

1. Empleado: puede capturar bitácoras (sólamente aquellas a las que tenga asignado el permiso de escritura) y generar reportes de bitácoras (sólamente aquellas a las que tenga asignado el permiso de lectura o escritura)
2. Supervisor: básicamente puede hacer lo mismo que un empleado, pero además tiene empleados asignados bajo su cargo cuyas bitácoras capturadas, el supervisor podrá revisar, editar y autorizar o rechazar. También puede agregar manuales a las bitácoras (sólamente aquellas a las que tenga asignado el permiso de escritura). Finalmente, se encarga de administrar el inventario de las bitácoras a las cuales tenga permisos de escritura únicamente. 
3. Gerente: puede únicamente generar reportes de todas las bitácoras del sistema, pero la información coincidirá únicamente con la de la zona a la cuál está registrado el usuario
4. Director: puede hacer lo mismo que el gerente, pero puede cambiar de zona y generar reportes en cada una de ellas
5. Administrador: puede controlar los aspectos generales del sistema, como agregar y remover usuarios, cambiar sus contraseñas, agregar firmas de supervisores, asignar empleados a supervisores, agregar zonas, asignar permisos de acceso a bitácoras a los usuarios, asignar roles a los usuarios, etc. 