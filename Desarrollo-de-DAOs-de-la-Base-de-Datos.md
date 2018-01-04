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

#### protected get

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
  function getByID($id) {
    return parent::get('*', [ 'id' => $id ]);
  }
}

/* ... */
$productsTable = new Products();
$product = $productsTable->getByID(2);
echo $product['name']; // Cucumber
```

#### protected select

Esta función es similar a `DataBaseTable::get`, excepto que retorna todas las instancias que cumplan las condiciones de filtrado especificadas en `where`, en lugar de sólo la 1ra. Si ninguna instancia pudo ser encontrada, entonces esta función retorna `NULL`. 

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| columns | `array<string>` | La lista de los nombres de las columnas que van a ser leídas de la tabla |
| where (opcional) | `array<any>` | Las condiciones con las que se filtrarán los datos leídos de la base de datos. Para saber cómo funciona, lea [ésta](https://medoo.in/api/where) documentación. |
| joins (opcional) | `array<any>`| Las condiciones con las que la tabla se mezclará con otra por medio de una sentencia JOIN; lea [ésta](https://medoo.in/api/select) documentación para saber cómo funciona. | 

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
  function selectByQuantity($quantity) {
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

#### protected has

Esta función retorna verdadero o falso, dependiendo si encuentra instancias en la base de datos que cumplan con las condiciones de filtrado especificadas en `where`. 

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| where | `array<any>` | Las condiciones con las que se filtrarán los datos leídos de la base de datos. Para saber cómo funciona, lea [ésta](https://medoo.in/api/where) documentación. |
| joins (opcional) | `array<any>`| Las condiciones con las que la tabla se mezclará con otra por medio de una sentencia JOIN; lea [ésta](https://medoo.in/api/select) documentación para saber cómo funciona. | 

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
  function hasByName($name) {
    return parent::has([ 'name' => $name ]);
  }
}

/* ... */
$productsTable = new Products();
$hasBroccoli = $productsTable->hasByName('Broccoli');
echo $hasBroccoli; // FALSE
```

#### protected insert

Inserta una lista de nuevos renglones especificada en `rows` a la tabla, retornando el número de renglones insertados. 

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| rows | `array<any>` | La lista de renglones que van a ser insertados. Cada elemento es un arreglo asociativo que lista los valores de cada columna de cada renglón que será insertado a la tabla. Para obtener información más detallada, lea [ésta](https://medoo.in/api/insert) documentación. |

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
  function insert($rows) {
    parent::insert($rows);
  }
}

/* ... */
$productsTable = new Products();
$productsTable->insert([
  [
    'name' => 'Broccoli',
    'quantity' => 500
  ],
  [
    'name' => 'Cabbage',
    'quantity' => 300
  ]
]);
/*
  | id | name     | quantity |
  |----|----------|----------|
  |  1 | Tomato   | 100      |
  |  2 | Cucumber | 200      |
  |  3 | Carrot   | 50       |
  |  4 | Broccoli | 500      |
  |  5 | Cabbage  | 300      |
*/
```

#### protected update

Esta función modifica los valores en la tabla que cumplan con las condiciones de filtrado especificadas en `where` y retorna el número de renglones modificados. 

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| newValues | `array<any>` | Los nuevos valores substitutos a ingresar a la tabla organizados por columnas. Para saber cómo funciona, lea [ésta](https://medoo.in/api/update) documentación.  |
| where | `array<any>` | Las condiciones con las que se filtrarán los datos leídos de la base de datos. Para saber cómo funciona, lea [ésta](https://medoo.in/api/where) documentación. |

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
  function updateQuantityByID($id, $quantity) {
    parent::update(
      [ 'quantity' => $quantity],
      [ 'id' => $id ]
    );
  }
}

/* ... */
$productsTable = new Products();
$productsTable->updateQuantityByID(1, 150);
/*
  | id | name     | quantity |
  |----|----------|----------|
  |  1 | Tomato   | 150      |
*/
```

#### protected delete

Esta función borra de la tabla todas aquellas instancias que cumplan con las condiciones de filtrado especificadas en `where` y retorna el número de renglones borrados. 

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| where | `array<any>` | Las condiciones con las que se filtrarán los datos leídos de la base de datos. Para saber cómo funciona, lea [ésta](https://medoo.in/api/where) documentación. |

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
  function deleteByID($id) {
    parent::delete([
      'id' => $id
    ]);
  }
}

/* ... */
$productsTable = new Products();
$productsTable->deleteByID(1);
/*
  | id | name     | quantity |
  |----|----------|----------|
  |  2 | Cucumber | 200      |
  |  3 | Carrot   | 50       |
*/
```

#### protected count

Retorna el número de instancias de la tabla que cumplen con las condiciones de filtrado especificadas en `where`. 

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| where | `array<any>` | Las condiciones con las que se filtrarán los datos leídos de la base de datos. Para saber cómo funciona, lea [ésta](https://medoo.in/api/where) documentación. |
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
  function countByQuantity($quantity) {
    return parent::count([
      'quantity[>=]' => $quantity
    ]);
  }
}

/* ... */
$productsTable = new Products();
$numProducts = $productsTable->countByQuantity(200);
echo $numProducts; // 1
```

Como se pudieron ver en los ejemplos, al crear un DAO con `fsm\database\DataBaseTable`, se pueden usar los métodos de esta clase para abstraer las sentencias internas que se utilizan para acceder a la tabla de la base de datos. Además de éstos métodos, se pueden utilizar los siguientes atributos:

| Atributo | Tipo | Descripción | 
|---------------|-------|-----------------|
| table | `string` | El nombre de la tabla que está siendo representada por la clase. |
| dataBase | `object` | Instancia de `\medoo` que se utiliza para acceder directamente a todas las funciones del API. | 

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
  function getQuantityTotal($quantity) {
    // visita https://medoo.in/api/sum para conocer más
    return parent::$dataBase->sum(
      $this->table,
      'quantity'
    );
  }
}

/* ... */
$productsTable = new Products();
$quantityTotal = $productsTable->getQuantityTotal();
echo $quantityTotal; // 350
```

### fsm\database\InsertableTable

Esta es otra clase que se puede utilizar para crear otros DAOs. Esta hereda de `fsm\database\DataBaseTable` y contiene una versión pública de la función `insert`, que permite insertar nuevos renglones en la tabla.

#### public insert

Inserta una lista de nuevos renglones especificada en `rows` a la tabla, retornando el número de renglones insertados. 

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| rows | `array<any>` | La lista de renglones que van a ser insertados. Cada elemento es un arreglo asociativo que lista los valores de cada columna de cada renglón que será insertado a la tabla. Para obtener información más detallada, lea [ésta](https://medoo.in/api/insert) documentación. |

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
class Products extends InsertableTable
{
  function __construct() {
    // El constructor de InsertableTable recibe como 
    // entrada el nombre de la tabla que representa
    parent::__construct('products');
  }
  
  /* ... */
}

/* ... */
$productsTable = new Products();
$productsTable->insert([
  [
    'name' => 'Broccoli',
    'quantity' => 500
  ],
  [
    'name' => 'Cabbage',
    'quantity' => 300
  ]
]);
/*
  | id | name     | quantity |
  |----|----------|----------|
  |  1 | Tomato   | 100      |
  |  2 | Cucumber | 200      |
  |  3 | Carrot   | 50       |
  |  4 | Broccoli | 500      |
  |  5 | Cabbage  | 300      |
*/
```

### fsm\database\ToggableItemsTable

Esta es otra clase que se puede utilizar para crear DAOs. Esta clase hereda de `fsm\database\InsertableTable` y además provee métodos adicionales que permiten cambiar el estado de alguna instancia de la tabla para indicar si esta activo o no. Esta clase fue diseñada para ser utilizada únicamente con tablas que tengan una columna llamada `is_active` que sea de tipo booleano. 

#### public toggleActivationByID

Esta es la función que cambiará el estado de la bandera `is_active` por su valor inverso. 

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| itemID | `uint` | El ID del renglón cuya bandera será modificada |

```php
/*
  Suponiendo que la tabla es la siguiente: 
  | id | name     | quantity | is_active |
  |----|----------|----------|-----------|
  |  1 | Tomato   | 100      |    1      |
  |  2 | Cucumber | 200      |    1      |
  |  3 | Carrot   | 50       |    1      |
*/
class Products extends ToggableItemsTable
{
  function __construct() {
    // El constructor de ToggableItemsTable recibe como 
    // entrada el nombre de la tabla que representa
    parent::__construct('products');
  }
  
  /* ... */
}

/* ... */
$productsTable = new Products();
$productsTable->toggleActivationByID(1);
/*
  | id | name     | quantity | is_active |
  |----|----------|----------|-----------|
  |  1 | Tomato   | 100      |    0      |
  |  2 | Cucumber | 200      |    1      |
  |  3 | Carrot   | 50       |    1      |
*/
```

### fsm\database\OrderedItemsTable

Esta clase hereda de `fsm\database\ToggableItemsTable` y además ofrece métodos que permiten asignar el orden de las instancias listadas en la tabla. Esta clase fue diseñada para ser utilizada únicamente con tablas que tengan tanto una columna llamada `is_active` que sea de tipo booleano, como otra llamada `position`, que sea un valor entero positivo. 

#### public updatePositionByID

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| id | `uint` | El ID del renglón cuya bandera será modificada |
| position | `uint` | El número ordinal que será asignado como la posición que tiene el objeto en la tabla. |

 Ejemplo: 
 
```php
/*
  Suponiendo que la tabla es la siguiente: 
 | id | name     | quantity | is_active | position |
 |----|----------|----------|-----------|----------|
 |  1 | Tomato   | 100      |    1      |     1    |
 |  2 | Cucumber | 200      |    1      |     2    |
 |  3 | Carrot   | 50       |    1      |     3    |
*/
class Products extends OrderedItemsTable
{
  function __construct() {
    // El constructor de OrderedItemsTable recibe como 
    // entrada el nombre de la tabla que representa
    parent::__construct('products');
  }
  
  /* ... */
}

/* ... */
$productsTable = new Products();
$productsTable->updatePositionByID(1, 3);
$productsTable->updatePositionByID(3, 1);
/*
 | id | name     | quantity | is_active | position |
 |----|----------|----------|-----------|----------|
 |  1 | Tomato   | 100      |    1      |     3    |
 |  2 | Cucumber | 200      |    1      |     2    |
 |  3 | Carrot   | 50       |    1      |     1    |
*/
```

### fsm\database\LogTable

Esta es una clase abstracta que hereda de `fsm\database\InsertableTable`. El objetivo es obligar al desarrollador implementar una instancia del método `selectByCaptureDateID`, para que se puedan recuperar los datos de los reportes de las bitácoras sólamente con el ID de la fecha de captura.

## fsm\database\TableFactory

Esta clase es la que se utiliza para recuperar instancias a los DAOs del sistema sin preocuparse de crearlos o destruirlos explícitamente. Esta clase también se encarga de reciclar instancias creadas previamente, para ahorrar memoria. 

### Constructor

El constructor de esta clase requiere 2 parámetros:

| Parámetro | Tipo | Descripción | 
|---------------|-------|-----------------|
| namespace | `string` | El nombre de espacio al cual pertenecen los DAOs que que `fsm\database\TableFactory` podrá crear. | 
| tablesClassDefinitions | `array<any>` | Arreglo asociativo que define la lista de los archivos donde se encuentran las definiciones de los DAOs a ser creados. |

Ejemplo:

```php
require_once realpath(__DIR__.'/TableFactory.php');
use fsm\database\TableFactory;

$daoFactory = new TableFactory(
  'fsm\database\',
  [
    'Products' => realpath(__DIR__.'/Products.php'),
    /* ... */
  ]
);

$productsTable = $daoFactory->get('Products');
```

### public get

Como se observó en el ejemplo anterior, se pueden recuperar instancias a los DAOs declarados en el constructor de `fsm\database\TableFactory` usando el método `get`, el cuál recibe únicamente como parámetro el  nombre del DAO cuya instancia se quiere recuperar. Este nombre debe coincidir con el nombre declarado en `tablesClassDefinitions` del constructor. 