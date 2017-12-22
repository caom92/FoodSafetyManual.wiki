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

### Users

| Columna | Tipo | Atributos | ¿Nulo? | Valor por defecto |
|---------|------|-----------|--------|-------------------|
| id | INT | UNSIGNED AUTO_INCREMENT | No | N/A |
| is_active | BOOLEAN | | No | N/A |
| role_id | INT | UNSIGNED | No | N/A |
| zone_id | INT | UNSIGNED | No | N/A | 
| employee_num | INT | UNSIGNED | No | N/A |
| first_name | TINYTEXT | | No | N/A |
| last_name | TINYTEXT | | No | N/A |
| login_name | VARCHAR(64) | | No | N/A |
| login_password | CHAR(60) | | No | N/A |
| signature_path | TINYTEXT | | Yes | N/A |