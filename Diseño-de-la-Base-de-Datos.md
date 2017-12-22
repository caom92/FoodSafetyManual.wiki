# Diseño de la Base de Datos

El siguiente artículo describe el diseño general de la base de datos del sistema. 

## Nomenclatura

Las tablas del sistema sigue ciertas reglas de nomenclatura con el fin de identificar fácilmente a qué bitácora pertenecen. Los nombres de las tablas siguen el siguiente formato:

`{programa}_{módulo}_{nombre abreviado de la bitácora}_{nombre actual de la tabla}`

Las primeras 3 partes de la tabla se conocen como "sufijo". Por ejemplo si una tabla pertenece al Pre-Operativo se llamaría: 

`gmp_packing_preop_{nombre de la tabla}`

En este caso, el sufijo es: `gmp_packing_preop`. Cualquier tabla que no tenga un sufijo, se considera que es una tabla que no pertenece a ninguna bitácora en particular. 

## General

![Diagrama de relaciones](https://drive.google.com/file/d/1Ut2RIa3rWS9G1OUE-KFplagjSwS0vgbi/view?usp=sharing)