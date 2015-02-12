# Bienvenido a la Wiki de pulsePHP!

PHP **RESTful** API

1. Introducción a **pulsePHP**
	* [Requerimientos](#requerimientos)
	* [Instalacion](#instalacion)
	* [Configuracion](#configuracion)
	* [Licencia](#licencia)

2. **pulsePHP** en acción
	* [Esquema de pulsePHP]()
	* [Configuracion interna de pulsePHP]()
	* [Routing Basico](https://github.com/diniremix/pulsePHP/wiki/routing)
	* [Configuracion de Bases de datos](https://github.com/diniremix/pulsePHP/wiki/databases)
	* [Consultas a Bases de datos](https://github.com/diniremix/pulsePHP/wiki/queries)
	* [Modelos](#modelos)
	* [Controladores](#controladores)
	* [Autenticacion]()
	* [Funciones de utilidad]()


## Requerimientos
PHP >= **5.3.8**


## Instalacion
Clonar este repositorio y alojarlo en una carpeta publica de su servidor web

	git clone git://github.com/diniremix/pulsePHP.git


Puede también descargar la versión mas reciente de **pulsePHP** [por aquí](https://github.com/diniremix/pulsePHP/archive/master.zip)


## Configuracion
Si bien **pulsePHP** viene con una configuración basica y listo para usar, por defecto no se usa ningún Motor de Bases de Datos, puede cambiar esto, modificando el archivo **/app/config/databases.php**, ubicar la línea siguiente:
 
```php
'DB_DEFAULT' => 'none',
```
y reemplazar por el Motor de Bases de Datos de su preferencia, para más información véase el [apartado de Bases de Datos.](https://github.com/diniremix/pulsePHP/wiki/databases)

**Ejemplo:**
```php
'DB_DEFAULT' => 'mysql',
```

## Licencia
**PulsePHP** es Software de código abierto bajo la licencia **MIT**
[MIT license](http://opensource.org/licenses/MIT)

El texto completo de la licencia puede ser encontrado en el archivo **MIT-LICENSE.txt**