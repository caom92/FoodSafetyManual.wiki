# Diseño de la Base de Datos

El siguiente artículo describe el diseño general de la base de datos del sistema. 

## Nomenclatura

Las tablas del sistema sigue ciertas reglas de nomenclatura con el fin de identificar fácilmente a qué bitácora pertenecen. Los nombres de las tablas siguen el siguiente formato:

`{programa}_{módulo}_{nombre abreviado de la bitácora}_{nombre actual de la tabla}`

Las primeras 3 partes de la tabla se conocen como "sufijo". Por ejemplo si una tabla pertenece al Pre-Operativo se llamaría: 

`gmp_packing_preop_{nombre de la tabla}`

En este caso, el sufijo es: `gmp_packing_preop`. Cualquier tabla que no tenga un sufijo, se considera que es una tabla que no pertenece a ninguna bitácora en particular. 

## General

![Diagrama de relación](https://github.com/caom92/FoodSafetyManual/blob/carlos/img-storage/chart1.png?raw=true)

### users

Esta tabla contiene la información de todos los usuarios registrados en el sistema.

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto | Descripción |
|---------|------|-----------|--------|-------------------|-------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A | El ID de cada renglón de la tabla |
| is_active | BOOLEAN | | No | N/A | Bandera que indica si la cuenta de usuario está activa o no |
| role_id | INT | UNSIGNED | No | N/A | El ID del rol que tiene asignado el usuario |
| zone_id | INT | UNSIGNED | No | 1 | El ID de la zona a la que pertenece el usuario |
| employee_num | INT | UNSIGNED | No | N/A | El número de identificación del empleado en la empresa |
| first_name | TINYTEXT | | No | N/A | El nombre del empleado |
| last_name | TINYTEXT | | No | N/A | El apellido del empleado |
| login_name | VARCHAR(64) | | No | N/A | Nombre de la cuenta del usuario |
| login_password | CHAR(60) | | No | N/A | Contraseña para iniciar sesión |
| signature_path | TINYTEXT | | Yes | N/A | El URL de donde se puede recuperar la imágen de la firma del usuario (sólo supervisores) |

### zones

Esta tabla contiene la información de las zonas de la empresa.

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto | Descripción |
|---------|------|-----------|--------|-------------------|-------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A | El ID de cada renglón de la tabla |
| name | CHAR(3) | | No | N/A | El nombre de la zona | 
| company_name | TINYTEXT | | No | N/A | El nombre oficial de la zona |
| address | TINYTEXT | | No | N/A | La dirección oficial de la zona |
| logo_path | TINYTEXT | | No | N/A | El URL de la imágen del logo oficial de la zona |

### roles

Esta tabla contiene la información de los roles de usuario. 

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto | Descripción |
|---------|------|-----------|--------|-------------------|-------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A | El ID de cada renglón de la tabla |
| name | TINYTEXT | | No | N/A | El nombre del rol |

### programs

Esta tabla contiene la información de los programas de bitácoras del sistema.

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto | Descripción |
|---------|------|-----------|--------|-------------------|-------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A | El ID de cada renglón de la tabla |
| name | CHAR(3) | | No | N/A| El nombre del programa |

### modules

Esta tabla contiene la información de los módulos de bitácoras del sistema. 

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto | Descripción |
|---------|------|-----------|--------|-------------------|-------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A | El ID de cada renglón de la tabla |
| program_id | INT | UNSIGNED | No | N/A | El ID del programa al cual pertenece el módulo |
| name | TINYTEXT | | No | N/A | El nombre del módulo | 

### logs

Esta tabla contiene la información de las bitácoras del sistema. 

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto | Descripción |
|---------|------|-----------|--------|-------------------|-------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A | El ID de cada renglón de la tabla |
| module_id | INT | UNSIGNED | | No | N/A | El ID del módulo al cual pertenece la bitácora |
| has_inventory | BOOLEAN | | No | TRUE | Bandera que indica si la bitácora requiere un inventario o no |
| name_suffix | TINYTEXT | | No | N/A | El sufijo de la bitácora | 
| manual_url | TINYTEXT | | No | N/A | El URL donde se puede recuperar el manual PDF de la bitácora |
| name | TINYTEXT | | No | N/A | El nombre de la bitácora |

### privileges

Esta tabla contiene la información de los privilegios de las bitácoras que pueden asignarse a un empleado.

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto | Descripción |
|---------|------|-----------|--------|-------------------|-------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A | El ID de cada renglón de la tabla |
| name | TINYTEXT | | No N/A | El nombre del privilegio | 

### users_logs_privileges

Esta tabla describe los privilegios de acceso que tiene cada usuario a las bitácoras del sistema. 

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto | Descripción |
|---------|------|-----------|--------|-------------------|-------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A | El ID de cada renglón de la tabla |
| user_id | INT | UNSIGNED | No | N/A | El ID del usuario cuyo privilegio es descrito por este renglón | 
| log_id | INT | UNSIGNED | No | N/A | El ID de la bitácora cuyo privilegio es descrito por este renglón |
| privilege_id | INT | UNSIGNED | No | N/A | El ID del privilegio asignado al usuario |

### supervisors_employees

Esta tabla indica los empleados asignados a cada supervisor del sistema.

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto | Descripción |
|---------|------|-----------|--------|-------------------|-------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A | El ID de cada renglón de la tabla |
| supervisor_id | INT | UNSIGNED | No | N/A | El ID del supervisor cuyo empleado en cuestión quedará registrado en éste renglón | 
| employee_id | INT | UNSIGNED | No | N/A | El ID del empleado que quedará registrado bajo el cargo del supervisor de éste renglón |