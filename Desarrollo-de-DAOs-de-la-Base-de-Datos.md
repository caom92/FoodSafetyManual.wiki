# Interacción con la BD con DAOs

Casi todos los servicios del sistema requieren interactuar con la base de datos para realizar operaciones en ella. Esto se logra por medio de interfaces conocidas como DAOs (Data Access Objects). Estas interfaces abstraen las sentencias SQL que se ejecutan en la base de datos, lo que facilita su organización lógica y su reutilización. 

## Requerimientos

Las interfaces DAOs del sistema fueron programadas utilizando el API de [Medoo](https://medoo.in/doc), se recomienda leer la documentación correspondiente para tener una mejor familiarización con los DAOs del sistema. 

## Instrucciones de desarrollo con DAOs

A continuación se describirán las instrucciones sobre cómo utilizar los DAOs para interactuar con la base de datos y sobre cómo agregar DAOs nuevos.

### fsm\database\DataBaseTable

Para crear un nuevo DAO, se debe crear una clase que herede de `fsm\database\DataBaseTable`. De esta forma, la clase podrá usar las funciones de Medoo directamente. 

```php
require_once realpath(__DIR__.'/DataBaseTable.php');
use fsm\database\DataBaseTable;

class Products extends DataBaseTable
{
  function __construct() {
    // El constructor de DataBaseTable recibe como 
    // entrada el nombre de la tabla que representa
    parent::__construct('products');
  }
}
```

Las funciones que se heredan de `DataBaseTable` son las que se listan a continuación 

#### fsm\database\DataBaseTable::get

Esta función lee la tabla y retorna la 1ra instancia que cumpla con las condiciones especificadas en  `where` en forma de un arreglo asociativo con los datos de las columnas solicitadas en `columns`. Si ninguna instancia pudo ser encontrada, entonces esta función retorna `NULL`.

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| columns | `array<string>` | La lista de los nombres de las columnas que van a ser leídas de la tabla |
| where (opcional) | `array<any>` | Las condiciones con las que se filtrarán los datos leídos de la base de datos. Para saber cómo funciona, lea [ésta](https://medoo.in/api/where) documentación. |

Ejemplo: 

```php
/*
  Suponiendo que la tabla es la siguiente: 
  | id | name     | quantity |
  |----|----------|----------|
  |  1 | Tomato   | 100      |
  |  2 | Cucumber | 200      |
  |  3 | Carrot   | 50       |
*/
class Products extends DataBaseTable
{
  /* ... */
  getByID($id) {
    return parent::get('*', [ 'id' => $id ]);
  }
}

/* ... */
$productsTable = new Products();
$product = $productsTable->getByID(2);
echo $product['name']; // Cucumber
```

### fsm\database\DataBaseTable::select

Esta función es similar a `DataBaseTable::get`, excepto que retorna todas las instancias que cumplan las condiciones de filtrado especificadas en `where`, en lugar de sólo la 1ra. Si ninguna instancia pudo ser encontrada, entonces esta función retorna `NULL`. 

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| columns | `array<string>` | La lista de los nombres de las columnas que van a ser leídas de la tabla |
| where (opcional) | `array<any>` | Las condiciones con las que se filtrarán los datos leídos de la base de datos. Para saber cómo funciona, lea [ésta](https://medoo.in/api/where) documentación. |
| joins (opcional) | `array<any>`| Las condiciones con las que la tabla se mezclará con otra por medio de una sentencia JOIN; lea [ésta](https://medoo.in/api/select) documentación para saber cómo funciona. | 

```php
/*
  Suponiendo que la tabla es la siguiente: 
  | id | name     | quantity |
  |----|----------|----------|
  |  1 | Tomato   | 100      |
  |  2 | Cucumber | 200      |
  |  3 | Carrot   | 50       |
*/
class Products extends DataBaseTable
{
  /* ... */
  selectByQuantity($quantity) {
    return parent::select('*', [ 'quantity[>=]' => $quantity ]);
  }
}

/* ... */
$productsTable = new Products();
$productList = $productsTable->selectByQuantity(100);

foreach ($productList as $product) {
  echo "{$product['name']} ";
} // Tomato Cucumber
```

#### fsm\database\DataBaseTable::has


