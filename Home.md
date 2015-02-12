# Bienvenido a la Wiki de pulsePHP!

PHP **RESTful** API

* [Requerimientos]()
* [Instalacion]()
* [Configuracion]()
* [Routing Basico]()
* [Bases de datos]()
* [Licencia]()

## Requerimientos
PHP >= **5.3.8**

## Instalación
Clonar este repositorio y alojarlo en una carpeta publica de su servidor web

	git clone git://github.com/diniremix/pulsePHP.git


Puede también descargar la versión mas reciente de **pulsePHP** [por aquí](https://github.com/diniremix/pulsePHP/archive/master.zip)

## Configuración
Si bien **pulsePHP** viene con una configuración basica y listo para usar, por defecto no se usa ningún Motor de Bases de Datos, puede cambiar esto, modificando el archivo **/app/config/databases.php**, ubicar la línea siguiente:
 
```php
'DB_DEFAULT' => 'none',
```
y reemplazar por el Motor de Bases de Datos de su preferencia, para más información véase el apartado de Bases de Datos.

**Ejemplo:**
```php
'DB_DEFAULT' => 'mysql',
```