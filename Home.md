# Food Safety Manual Wiki

Bienvenido a la documentación del proyecto Espresso. Aquí podrá encontrar información relevante que le permita:

* Comprender el funcionamiento básico interno del proyecto
* Aprender cómo editar la funcionalidad actual del proyecto o agregar funcionalidad nueva

Esta documentación está dirigida a los desarrolladores de nuestra empresa y se asume que el lector tiene conocimiento previo de desarrollo web (frontend y backend), así como también un manejo básico de las herramientas de desarrollo y APIs específicos que se utilizaron en éste proyecto.

## Contexto Histórico

Agroproductos Del Cabo S.A. de C.V. es una productora y empacadora de productos agrícolas 100% orgánicos en México y EEUU. En este caso, "100% orgánico" quiere decir que los productos fueron cultivados sin recurrir al uso de ningún tipo de químico artificial (como pesticidas o fertilizantes) para el cultivo de sus productos, lo cual implica que, para autorizar la venta de sus productos, la empresa debe recurrir a un número de organizaciones certificadoras que avalan que los productos son aptos para el consumo humano y no representan un riesgo a la salud. Para ello, estas organizaciones certificadoras establecen una serie de lineamientos y estándares que, de ser implementados por la compañía, deben de cumplirse en todo momento por el personal. Algunos ejemplos de estos lineamientos pueden ser las buenas prácticas de manufactura, o reglamentos de salud e higiene del personal. Aunque cada organización certificadora implementa programas y reglamentos diferentes, casi todos siguen el mismo proceso general:

* Las actividades de los empleados se registran periódicamente en bitácoras
* Al final del año, un auditor revisa los reportes de dichas bitácoras con el fin de asegurarse de que los reglamentos se llevaron a cabo
* Si la empresa cumplió con los lineamientos correctamente, se certifican sus productos como aptos para el consumo humano.

Aunque el proceso es sencillo a grandes rasgos, la dificultad de llevar un control eficiente de estas bitácoras yace en el hecho de que cada programa implementado vigila un aspecto diferente en el proceso de producción de la empresa, por lo que si la empresa desea estar completamente certificada en todas y cada una de las areas que conforman su proceso de producción, es necesario que implemente más de un programa y por ende acuda a más de una organización certificadora. Esto provoca que se cuente con un gran número de bitácoras diferentes que deben llenarse diariamente, distribuídas en todos los diferentes departamentos de la empresa. 

Con el fin de llevar un control estandarizado y agilizar el proceso de captura de las bitácoras de todos los programas de certificación que tiene implementada la empresa, la empresa nos contrató para desarrollar este proyecto, el cual pretende funcionar como un catálogo digital de todos los programas de certificación que tiene implementada la empresa actualmente y agilizar la captura de las bitácoras ofreciendo un sistema automatizado y estandarizado que las administre y almacene. De esta forma, la empresa podrá contener todas las bitacoras de todos sus programas de certificación en un mismo sistema y acceder instantáneamente a los reportes anuales que los auditores le soliciten. 

## Frameworks y APIs Utilizados

Para el desarrollo de éste proyecto, se hizo uso de las siguientes herramientas de desarrollo y APIs; esta documentación asume que el lector está familiarizadas con ellas. Si éste no es el caso, se le recomienda al lector visitar el sitio web oficial de estas herramientas y leer la documentación correspondiente. 

#### Frontend (Web):

* [NodeJS](https://nodejs.org/en/)
* [Angular](https://angular.io)
* [ng2-materialize](https://sherweb.github.io/ng2-materialize/home)
* [UI-Router](https://ui-router.github.io/ng2/)
* [TypeScript](https://www.typescriptlang.org)
* [Pug](https://pugjs.org/api/getting-started.html)
* [Less](http://lesscss.org/#)

#### Frontend (Mobile):

* [Ionic](https://ionicframework.com)

#### Backend:

* [Composer](https://getcomposer.org)
* [Slim](https://www.slimframework.com)
* [TCPDF](https://tcpdf.org/examples/)
* [PHPMailer](https://github.com/PHPMailer/PHPMailer)
* [Medoo](https://medoo.in)
