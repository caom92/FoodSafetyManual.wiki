# Servicios del Backend

El siguiente artículo describirá el diseño y funcionamiento del backend del sistema, además de explicar cómo puede expanderse con funcionalidad nueva.

## Requerimientos

El backend fue desarrollado en PHP utilizando los siguientes APIs:

- [Slim](https://www.slimframework.com/)
- [Monolog](https://github.com/Seldaek/monolog)
- [Medoo](https://medoo.in/)
- [PHPMailer](https://github.com/PHPMailer/PHPMailer)

Se recomienda leer la documentación correspondiente de cada uno para familiarizarse con ellos y comprender mejor el funcionamiento del sistema. 

## Diseño

El funcionamiento general del backend sigue el siguiente proceso:

1. El cliente hace una petición HTTP al servidor solicitando un servicio y enviando los datos de entrada necesarios para ejecutar dicho servicio
2. El servidor valida que los datos de entrada tengan los valores y formatos correctos 
3. Si los datos son correctos, el servidor ejecuta el servicio, lo cual comúnmente implica acceder a los valores de la base de datos, lo cual logra por medio de DAOs que fungen como una interfaz para cada tabla a acceder de la base de datos. Si los datos de entrada son inválidos, la ejecución del servicio se trunca y se genera un mensaje de error como resultado.
4. El servidor retorna el resultado generado por la ejecución del servicio en un objeto JSON al cliente

Si el desarrollador desea agregar nuevos servicios al sistema, de los 4 pasos mencionados anteriormente, sólo necesitará escribir código para el paso 3, el resto ya está automatizado dentro del funcionamiento del backend. 

Este diseño permite al desarrollador de backend despreocuparse de la implementación de tareas comúnes realizadas por el servidor y concentrarse únicamente en implementar la solución del problema núcleo que el servicio debe resolver. Así mismo, el desarrollador del frontend puede despreocuparse de la implementación interna del servicio y simplemente preocuparse por procesar el resultado que el servidor le responderá tras solicitar un servicio. Esto hace que el backend sea fácil de mantener y expander. 

## Instrucciones de desarrollo

### main.php

El desarrollo del backend comienza escribiendo el archivo **main.php**; este es el primer archivo que se ejecuta cuando el cliente solicita un servicio al servidor. Este archivo funge las siguientes funciones: 

- (Opcional) Define reglas de validación adicionales para los datos de entrada de los servicios usando `ServiceProvier::addValidationRules`
- (Opcional) Define las instancias de los objetos que podrán ser invocados por los servicios
- Define los servicios que podrán ser solicitados por el cliente
- Se instancia la clase `ServiceProvider`, cuyo constructor se utiliza para definir los 2 pasos anteriores
- Se ejecuta el método `ServiceProvider::serveRemoteClient` para iniciar la ejecución del servicio solicitado por el cliente

Revisaremos cada uno de estos pasos uno por uno, con ejemplos, para comprender cómo se lleva a cabo cada paso.

El primer paso descrito es definir reglas de validación adicionales. La mayoría de los servicios del backend necesitan que el cliente envíe datos de entrada para ser ejecutados, por ejemplo: para realizar una búsqueda en la base de datos por ID, se necesita el ID del elemento que se quiere buscar. Estos datos necesitan respetar ciertas reglas para garantizar de que el servicio podrá ejecutarse sin encontrarse con un error durante su ejecución, por ejemplo: si se espera recibir un ID, que es un número entero positivo, se debe revisar que no se esté recibiendo una letra, un número fraccionario, un número negativo, etc. Las reglas de validación permiten hacer estas revisiones de forma automática y generalizada, como veremos más adelante.

El sistema ya tiene programados un conjunto básico de reglas de validación (que serán mencionadas a detalle más adelante), pero en caso de que el desarrollador desee agregar sus propias reglas, puede hacerlo utilizando el método `ServiceProvider::addValidationRule`, como se muestra a continuación: 

```php
require_once realpath(
  __DIR__.'/ServiceProvider.php'
);

ServiceProvider::addValidationRule(
  'int', 
  function($scope, $name, $value, $options) {
    // revisamos si la variable es un entero
    $isInt = isInteger($value);

    // luego, revisamos si este valor debe estar dentro de 
    // algun intervalo
    $hasMinRule = isset($options['min']);
    $hasMaxRule = isset($options['max']);
    $hasRules = $hasMinRule || $hasMaxRule;

    // si el dato de entrada es entero...
    if ($isInt) {
      // y existen reglas adicionales de validacion por 
      // procesar
      if ($hasRules) {
        // calculamos los limites del intervalo
        $min = ($hasMinRule) ? $options['min'] : PHP_INT_MIN;
        $max = ($hasMaxRule) ? $options['max'] : PHP_INT_MAX;

        // y revisamos que el valor de la variable se 
        // encuentre dentro del intervalo
        if (!integerIsBetweenValues($value, $min, $max)) {
          throw new Exception(
            "Input argument '$name' is not within [$min, $max]",
            1
          );
        }
      }
    } else {
      // si la variable no posee un valor entro, notificamos 
      // al cliente
      throw new Exception(
        "Input argument '$name' is not an integer value",
        2
      );
    }
  }
);
```

El método `ServiceProvider::addValidationRule` requiere únicamente 2 parámetros de entrada:

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| name | `string` | El nombre de la regla de validación; este nombre es importante porque se utilizará para declarar las reglas de validación a aplicar a los argumentos de entrada de los servicios, como veremos más adelante. |
| callback | `function` | La función a ejecutar que validará los valores de entrada del servicio. |

Básicamente, `ServiceProvider::addValidationRule` asocia una función con un nombre. Cuando llega la hora de validar los datos de entrada, el servidor utiliza este nombre para invocar la función.

La función ingresada como `callback` debe estar definida con los siguientes parámetros:

| Parámetro | Tipo | Descripción |
|---------------|-------|-----------------|
| scope | `object` | Instancia de `\Slim\App` necesaria para acceder a otros objetos útiles para los servicios del servidor, como por ejemplo: una instancia a `fsm\database\TableFactory` el cual permite obtener instancias a las interfaces para interactuar con las tablas de la base de datos, una instancia a `\Monolog\Logger` que permite registrar mensajes en archivos logs, etc. |
| name | `string` | El nombre del parámetro de entrada enviado desde el cliente que será revisado por el validador. |
| value | `any` | El valor actual del parámetro de entrada enviado desde el cliente para ser revisado. |
| options | `map` | Arreglo asociativo con otras opciones de validación. Este parámetro es útil para definir parámetros adicionales para realizar la validación, como por ejemplo, si se está validando un número entero, `options` puede contener el valor máximo y/o mínimo que se desea que tenga dicho valor. |

 La función puede hacer cualquier cosa excepto modificar los valores recibidos como parámetros. La función tampoco necesita retornar ningún valor, pero si el parámetro de entrada enviado por el cliente no pasa la validación, la función puede lanzar una excepción, como es mostrado en el ejemplo mostrado anteriormente. Esta excepción será automáticamente capturada por Slim y retornará el mensaje de la excepción de regreso al cliente. 

Se puede utilizar `ServiceProvider::addValidationRule` para registrar tantas reglas de validación como sea necesario. 

Una vez que las reglas de validación fueron declaradas, se puede instanciar la clase `ServiceProvider`, configurando a la vez los servicios y los DAOs que serán utilizados por estos. 

```php
require_once realpath(
  dirname(__FILE__).'/dao/TableFactory.php'
);
require_once realpath(
  dirname(__FILE__).'/services/services.php'
);

$controller = new ServiceProvider([
  // instanciamos la clase fsm\database\TableFactory, el cual 
  // permite obtener instancias de las interfaces que permiten 
  // el acceso a las tablas de la base de datos
  'daoFactory' => function($config) use ($zone, /* ... */) {
    return new fsm\database\TableFactory(
      'fsm\database\\',
      $zone['tables'] +
      // ...
    );
  }],
  // listamos los servicios que puede proveer el servidor
  [ 
    // todos los servicios son accesibles usando el método HTTP POST
    'POST' => 
      $zone['services'] +
      // ...
  ]
);
```

El constructor de `ServiceProvider` posee los siguientes parámetros:

| Parámetro | Tipo | Descripción |
|---------------|-------|-----------------|
| globals | `map` | Arreglo asociativo que define las instancias de los objetos que podrán ser accesibles en los servicios por medio del parámetro `scope` |
| services | `map` | Arreglo asociativo que define los servicios que pueden ser solicitados por el cliente |

El primer parámetro asocia una instancia a un objeto con un nombre. Este nombre podrá después ser utilizado en los servicios para poder obtener dicha instancia y utilizarla por medio del parámetro `$scope`. En el ejemplo anterior, podemos ver que definimos una instancia a la clase `fsm\database\TableFactory` y le asociamos el nombre `daoFactory`, esto nos permitirá acceder a esta instancia en el servicio usando:  `$scope->daoFactory`. Nótese que en el parámetro `globals` del constructor de `ServiceProvider`, el valor de cada elemento en el arreglo asociativo no es directamente la instancia al objeto que se quiere asociar, sino que es una función que retorna la instancia. Esto nos permite poder realizar cualquier proceso que sea necesario para generar la instancia de dicho objeto, de ser necesario. Esta función debe estar definida con los siguientes parámetros: 

| Parámetro | Tipo | Descripción |
|---------------|-------|-----------------|
| config | `map` | Valores de configuración ingresados al instanciar la clase `\Slim\App` |

Rara vez se necesita utilizar estos parámetros, sin embargo. La función debe retornar una instancia a un objeto.

Dado que el parámetro `globals` del constructor de `ServiceProvider` es un arreglo asociativo, podemos asociar tantas instancias como sea necesario. 

El segundo parámetro del constructor de `ServiceProvider` es la lista de servicios. Esta lista es un arreglo asociativo que asocia el nombre del servicio con una dirección al archivo PHP con el código actual de dicho servicio. Especificar el nombre del archivo, en lugar de una función con el código actual del servicio permite acelerar la ejecución del programa, pues de esta forma, el intérprete de PHP no necesita definir las funciones de todos los servicios del servidor (que potencialmente pueden llegar a los cientos) cuando el cliente está solicitando únicamente 1 de ellos. En el ejemplo dado anteriormente, los elementos individuales del arreglo están abstraídos para facilitar la lectura, pero también pueden escribirse directamente, como por ejemplo:

```php
$controller = new ServiceProvider(
  [ /* ... */ ],
  [ 
    'POST' => [
      'check-session' => 
        realpath(dirname(__FILE__).'/check-session.php'),
      'login' => 
        realpath(dirname(__FILE__).'/login.php'),
      'logout' =>
        realpath(dirname(__FILE__).'/logout.php')
      // ...
    ]
  ]
);
```

Nótese que antes de describir la lista de servicios hay que primero describir el método HTTP con el cuál se invocan los servicios. Actualmente, únicamente usamos el método POST, sin embargo. 

Una vez instanciada el `ServiceProvider`, lo único que hace falta es invocar el método `ServiceProvider::serveRemoteClient`; esta función toma el nombre servicio solicitado por el cliente y lo busca en la lista de servicios definida para ejecutarlo. 

```php
$controller->serveRemoteClient();
```

### Declarando los servicios

En la sección anterior explicamos cómo comenzar la ejecución del servidor, listando los servicios y los objetos que estos servicios pueden utilizar. Ahora explicaremos cómo definir dichos servicios. Observe el siguiente ejemplo: 

```php
$service = [
  'requirements_desc' => [
    /* ... */
  ],
  'callback' => function($scope, $request) {
    // ...
  }
];
```

Para declarar un servicio, deben seguirse las siguientes reglas: 

1. Cada servicio debe colocarse dentro de su propio archivo PHP aislado; recuerde que para evitar que el intérprete tenga que definir las funciones de todos los servicios, en **main.php** listamos únicamente las direcciones a estos archivos. 
2. Los servicios son declarados como un arreglo asociativo almacenado en una variable llamada `service`. El nombre de esta variable no puede cambiar, pues lo que el servidor hace para ejecutar el servicio es importar el archivo utilizando la dirección proporcionada en el constructor de `ServiceProvider` para recuperar el código del servicio. 
3. El arreglo asociativo del servicio debe contener 2 elementos: uno llamado `requirements_desc`, que describe los parámetros de entrada del servicio y las reglas de validación a serles aplicadas y `callback` que es la función que contiene el código actual del servicio.

La primera parte del servicio es el campo `requirements_desc`. Este es un arreglo asociativo cuyas llaves de sus elementos describen los nombres de los parámetros que el servicio recibirá como entrada. El valor de cada elemento será además otro arreglo asociativo que debe tener al menos 1 elemento llamado `type` , el cual es el que define el nombre de la regla de validación a serle aplicada a dicho parámetro. Este nombre de coincidir con el nombre de alguna de las reglas que ya están definidas por defecto o con alguna regla personalizada definida con `ServiceProvider::addValidationRule`. El resto de los elementos pueden ser valores opcionales que a las que las reglas de validación pueden acceder por medio del parámetro `$options`. Observe el siguiente ejemplo: 

```php
$service = [
  'requirements_desc' => [
    'username' => [
      'type' => 'string',
      'min_length' => 3
    ],
    'password' => [
      'type' => 'string',
      'min_length' => 6
    ]
  ],
  'callback' => /* ... */
];
```

En el ejemplo, podemos ver que estamos declarando 2 parámetros de entrada: `username` y `password`. Ambos están declarados como que son tipo `string` y deben tener un mínimo número de caracteres de longitud. 

Las reglas de validación que están soportadas actualmente, con sus respectivos valores opcionales son: 

<table>
  <thead>
    <th>type</th>
    <th>Descripción de Regla</th>
    <th>Opciones</th>
    <th>Tipo</th>
    <th>Descripción de Opción</th>
  </thead>
  <tbody>
    <tr>
      <td>number</td>
      <td>
        Un valor numérico (entero o racional, positivo o negativo, no importa)
      </td>
      <td>N/A</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td rowspan="2">int</td>
      <td rowspan="2">
        Número entero cuyo valor puede opcionalmente estar dentro de un intervalo numérico
      </td>
      <td>min</td>
      <td>int</td>
      <td>Límite inferior para el valor del parámetro</td>
    </tr>
    <tr>
      <td>max</td>
      <td>int</td>
      <td>Límite superior para el valor del parámetro</td>
    </tr>
    <tr>
      <td>float</td>
      <td>
        Número racional de coma flotante (positivo o negativo, no importa)
      </td>
      <td>N/A</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td rowspan="3">string</td>
      <td rowspan="3">Cadena de texto</td>
      <td>length</td>
      <td>int</td>
      <td>
        Longitud de caracteres exacta que la cadena debe tener, mutulmente exclusivo con min_length y max_length
      </td>
    </tr>
    <tr>
      <td>min_length</td>
      <td>int</td>
      <td>
        El número mínimo de caracteres que la cadena debe tener de largo
      </td>
    </tr>
    <tr>
      <td>max_length</td>
      <td>int</td>
      <td>
        El número máximo de caracteres que la cadena debe tener de largo
      </td>
    </tr>
    <tr>
      <td>email</td>
      <td>Dirección de correo electrónico</td>
      <td>N/A</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>bool</td>
      <td>Valor booleano</td>
      <td>N/A</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>datetime</td>
      <td>Fecha y/u hora</td>
      <td>format</td>
      <td>string</td>
      <td>
        Cadena que determina el formato en el que se debe presentar la fecha. Este formato sigue las reglas definidas <a href="http://php.net/manual/en/function.date.php">aquí</a>.
      </td>
    </tr>
    <tr>
      <td>array</td>
      <td>Arreglo de datos</td>
      <td>values</td>
      <td>any</td>
      <td>
        El tipo de datos de los elementos. Los elementos pueden tener un tipo de dato simple, pueden ser objetos con varios atributos de tipos heterogéneos, o pueden ser arreglos (observe el ejemplo de a continuación).
      </td>
    </tr>
  </tbody>
</table>

A continuación se presenta un ejemplo de cómo se pueden declarar arreglos como argumentos de entrada de un servicio con `requirements_desc`:

```php
$service = [
  'requirements_desc' => [
    // declarando un arreglo de enteros positivos
    'numbers' => [
      'type' => 'array',
      'values' => [
        'type' => 'int'
        'min' => 0
      ]
    ],
    // declarando un arreglo de objetos de la bd
    'objects' => [
      'type' => 'array',
      'values' => [
        'id' => [
          'type' => 'int',
          'min' => 0
        ],
        'name' => [
          'type' => 'string',
          'max_length' => 255
        ]
      ]
    ]
    // declarando un arreglo bidimensional
    '2d' => [
      'type' => 'array',
      'values' => [
        'type' => 'array',
        'values' => [
          'type' => 'string',
          'max_length' => 128
        ]
      ]
    ]
  ],
  'callback' => /* ... */
];
``` 

La validación de los parámetros de entrada se realiza automáticamente **antes** de la ejecución del código del servicio, por lo que uno puede programar el servicio asumiendo que los valores recibidos son correctos y tienen el formato esperado. 

Una vez declarados los argumentos de entrada del servicio, el siguiente paso es declarar el servicio. Los servicios no son más que funciones declaradas en el campo `callback` con la siguiente firma:

| Parámetro | Tipo | Descripción |
|---------------|-------|-----------------|
| scope | any | Instancia de `\Slim\App` que contiene los objetos declarados como el primer argumento del constructor de `ServiceProvider`. Por ejemplo, si declaramos `daoFactory`, podremos acceder a esa instancia con: `$scope->daoFactory`. |
| request | any | Arreglo asociativo que contiene los argumentos de entrada declarados en `requirements_desc`. Por ejemplo, si declaramos un argumento llamado `id`, podemos acceder a él con: `$request['id']`. |

La función del servicio puede utilizar las instancias de `scope` para realizar cualquier proceso que sea necesario. Cualquier cosa retornada con `return` será enviada de vuelta al cliente. Así mismo, cualquier error ocurrido que interrumpa la ejecución del servicio puede retornarse de vuelta al cliente en forma de una excepción. 

### Respuesta enviada al cliente

Todos los servicios retornan un JSON como respuesta al cliente que contiene el siguiente formato: 

<table>
  <thead>
    <th>Encabezado</th>
    <th>Atributo</th>
    <th>Tipo</th>
    <th>Descripción</th>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">meta</td>
      <td>return_code</td>
      <td>int</td>
      <td>
        El valor retornado como resultado de la ejecución del servicio. Un valor de 0 indica que el servicio terminó su ejecución con éxito.
      </td>
    </tr>
    <tr>
      <td>message</td>
      <td>string</td>
      <td>
        Mensaje que explica el significado del valor en return_code.
      </td>
    </tr>
    <tr>
      <td>data</td>
      <td>N/A</td>
      <td></td>
      <td>El objeto que contiene los datos generados por el servicio.</td>
    </tr>
  </tbody>
</table>

Este objeto JSON se construye automáticamente cuando la ejecución del servicio termina. Cualquier valor retornado con `return` en la función del servicio es colocado en el campo `data`, mientras que cualquier excepción es colocado en `meta`. 