# Practica 2: Migracion de una base de datos en MariaDB

## Portada

**Materia:** Administracion de Bases de Datos  
**Practica:** Practica 2 - Migracion de una base de datos en MariaDB  
**Nombre:** Axel Damian Sanchez Hernandez  
**Profesor:** ING Diego Alberto Bollas Paredes.

---

# Introduccion

En esta practica se migra una base de datos de MariaDB desde la terminal.

Se toma la base `biblioteca`, se crea una copia llamada `biblioteca_nueva` y se comprueba que se conserven los datos, las tablas, la vista y las relaciones entre las tablas.

Tambien se usan comandos para revisar los archivos y comprobar que la migración salio bien.

Primero se creo la base de datos `biblioteca`.

Después se creo la tabla `autores`, que guarda el nombre y el país de cada autor.

También se creo la tabla `libros`, con los libros y un campo `autor_id` que relaciona cada libro con su autor.

La clave foranea evita que se agregue un libro con un autor que no existe.

---

# Desarrollo

## 1. Preparar la carpeta de trabajo

Primero se creo una carpeta para guardar los archivos de la practica.

```bash
mkdir practica2
cd practica2
```

### Explicacion

- `mkdir practica2`: crea la carpeta llamada `practica2`.
- `cd practica2`: entra a la carpeta creada.


---

## 2. Crear la base de datos de origen

Entramos a MariaDB utilizando el usuario administrador.

```bash
mariadb -u root -p
```

Despues se creo la base de datos y las tablas.

```sql
CREATE DATABASE biblioteca;
USE biblioteca;

CREATE TABLE autores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais VARCHAR(50)
);

CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    anio INT,
    autor_id INT NOT NULL,
    FOREIGN KEY (autor_id) REFERENCES autores(id)
);
```

### Explicacion

Primero se creo la base de datos `biblioteca`.

Despues se creo la tabla `autores`, donde se guardan los nombres y paises de los autores.

Tambien se creo la tabla `libros`, donde se guardan los libros y el `autor_id` permite relacionar cada libro con su autor.


---

## 3. Insertar los datos

Se agregaron tres autores.

```sql
INSERT INTO autores (nombre, pais) VALUES
('Axelito Damian', 'Mexico'),
('Diego Alberto Bollas Paredes', 'Argentino'),
('Axel Tenorio', 'Argentino');
```

Despues se agregaron cuatro libros.

```sql
INSERT INTO libros (titulo, anio, autor_id) VALUES
('Cien anos de bebida', 1967, 1),
('El amor en el tec', 1985, 1),
('Ingenieros lecheros', 1963, 2),
('Del para para la univercidad', 1950, 3);
```

---

## 4. Crear una vista

Se creo una vista para mostrar los libros junto con el nombre de su autor.

```sql
CREATE VIEW v_libros_autor AS
SELECT l.titulo, l.anio, a.nombre AS autor
FROM libros l
JOIN autores a ON a.id = l.autor_id;
```

Para comprobarla:

```sql
SELECT * FROM v_libros_autor;
```

### Resultado esperado

Nos debe mostrar los cuatro libros junto con sus respectivos autores.



## 5. Registrar los datos del origen

Antes de la migracion se guardaron algunos resultados para poder compararlos despues.

```bash
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca.autores;
SELECT COUNT(*) AS libros FROM biblioteca.libros;
CHECKSUM TABLE biblioteca.autores, biblioteca.libros;"
```

### Resultado esperado

- Autores: 3
- Libros: 4
- Se obtiene un checksum para cada tabla.

Estos datos nos sirven como referencia para comprobar que el origen y el destino tengan la misma informacion.

### Comandos que no conocia.
```bash
CHECKSUM TABLE
```
sirve para detectar cambios o corrupcion de algunos datos y verifica cosistencias entre servidores.

```bash
SELECT COUNT(...)
```
sirve para contar registros o filas en una consulta SQL
---

## 6. Crear un respaldo antes de migrar

Antes de hacer la migracion se realizo un respaldo de seguridad.

```bash
mariadb-dump -u root -p --databases biblioteca > respaldo_previo.sql
```

Para comprobar que el archivo fue creado:

```bash
ls -lh respaldo_previo.sql
```

### Explicacion

`mariadb-dump` permite generar un archivo SQL con la informacion de la base de datos.

El archivo `respaldo_previo.sql` funciona como una copia de seguridad.


---

## 7. Exportar la base de datos

Ahora tenemos que hacer la exportacion de la base de datos sin utilizar `--databases`.

```bash
mariadb-dump -u root -p --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql
```

### Explicacion

- `--single-transaction`: realiza el respaldo dentro de una transaccion para mantener una copia consistente de los datos.
- `--routines`: incluye procedimientos y funciones.
- `--triggers`: incluye los triggers.
- `--events`: incluye los eventos.
- `biblioteca`: indica la base de datos que se va a exportar.
- `> biblioteca_migracion.sql`: guarda el resultado en un archivo SQL.

### Comando extra que no sabia

Para saber cuanto ocupa el archivo exportado:

```bash
du -h biblioteca_migracion.sql
```

---

## 8. Crear la base de datos de destino

Se creo una nueva base de datos llamada `biblioteca_nueva`.

```bash
CREATE DATABASE biblioteca_nueva;
```

Para comprobar que existe:

```bash
SHOW DATABASES;
```

---

## 9. Importar la base de datos

Importamos el archivo SQL en la nueva base de datos.

```bash
mariadb -u root -p biblioteca_nueva < biblioteca_migracion.sql
```

Si no aparece ningun mensaje de error, la importacion se realizo correctamente.

### Comando adicional aprendido

Y comprobamos las tablas de la nueva base:

```bash
SHOW TABLES FROM biblioteca_nueva;
```

---

# 10. Validar la migracion

## 10.1 Comparar la cantidad de registros

Se comprobaron los registros de la base original y de la base nueva.

```bash
mariadb -u root -p "
SELECT COUNT(*) AS autores FROM biblioteca_nueva.autores;
SELECT COUNT(*) AS libros FROM biblioteca_nueva.libros;
CHECKSUM TABLE biblioteca_nueva.autores, biblioteca_nueva.libros;"
```

### Resultado esperado

- Autores: 3
- Libros: 4
- Los valores de checksum deben coincidir con los obtenidos en la base original.

Si los valores coinciden, los datos no cambiaron durante la migracion.

---

## 10.2 Verificar la vista

La vista tambien se encuentre disponible en la nueva base.

```bash
SELECT * FROM biblioteca_nueva.v_libros_autor;
```

### Resultado esperado

Deben aparecer los mismos cuatro libros con sus autores.

---

## 10.3 Verificar la integridad referencial

Para comprobar que la clave foranea tambien se migro, se intento insertar un libro con un autor que no existe.

```bash
mariadb -u root -p -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"
```

### Resultado esperado

Debe aparecer un error de clave foranea.

Esto confirma que la relacion entre `libros` y `autores` sigue activa.

---

## 10.4 Verificar la estructura de la tabla

Se utilizo el siguiente comando:

```bash
mariadb -u root -p -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"
```

Este comando permite revisar la estructura completa de la tabla, incluyendo sus campos y la clave foranea.

### Comando adicional aprendido

Para revisar la estructura de una tabla de forma mas sencilla:

```sql
DESCRIBE biblioteca_nueva.libros;
```

Este comando muestra los campos, tipos de datos, claves y otras caracteristicas de la tabla.

---

# 11. Comparacion final

| Comprobacion | Origen | Destino | Coincide |
|---|---:|---:|---|
| Filas en autores | 3 | 3 | Si |
| Filas en libros | 4 | 4 | Si |
| Checksum autores | Anotado en practica | Anotado en practica | Si |
| Checksum libros | Anotado en practica | Anotado en practica | Si |
| Vista v_libros_autor funciona | Si | Si | Si |
| Clave foranea activa | Si | Si | Si |

Los valores de checksum deben sustituirse por los valores reales obtenidos durante la practica.

---

# 12. Comandos adicionales aprendidos


## Ver archivos con detalles

```bash
ls -lh
```

Muestra informacion como el tamano de los archivos.

## Ver las primeras lineas de un archivo

```bash
head archivo.sql
```

Sirve para revisar rapidamente el contenido inicial de un archivo.

## Ver el tamano de un archivo

```bash
du -h archivo.sql
```

Muestra cuanto espacio ocupa el archivo.


## Ver la estructura de una tabla

```sql
DESCRIBE libros;
```

Muestra los campos y tipos de datos de la tabla.


---

# 13. Resultado de la practica

La migracion se considero correcta cuando `biblioteca_nueva` tuvo los mismos datos que la base original.

Se comprobaron estos puntos:

- La cantidad de autores fue la misma.
- La cantidad de libros fue la misma.
- Los checksum coincidieron.
- La vista funciono bien.
- La clave foránea siguio activa.
- La estructura de las tablas se mantuvo.

Con esto se comprobo que la migracion conservo la informacion y las relaciones principales de la base de datos.

---

# Conclusiones

En esta practica se aprendio a migrar una base de datos de MariaDB usando solo la terminal.

Primero se creo la base de origen y se agregaron sus tablas y datos. Despues se hizo un respaldo antes de empezar la migracion. Luego se genero el archivo `biblioteca_migracion.sql`, se creo `biblioteca_nueva` y se importo la informacion. Al final se hicieron pruebas para confirmar que los datos, la vista y la clave foranea quedaron bien.

Lo mas importante fue comprobar el resultado, porque importar el archivo no garantiza que todo haya quedado completo. 

---

# Cuestionario

## 1. Por que se hace un respaldo antes de migrar?

Porque durante la migracion puede ocurrir un error y perderse informacion.

## 2. Para que sirve la opcion `--single-transaction`?

Hace el respaldo dentro de una transaccion, asi se obtiene una copia consistente.

## 3. Que diferencia hay entre exportar con y sin `--databases`?

Con `--databases`, el archivo SQL incluye las instrucciones para crear y seleccionar la base indicada.

Cuando no se utiliza, se exportan las tablas, datos y otros objetos sin incluir la creacion de la base de datos. Esto permite importar el contenido en una base con otro nombre, como se hizo con `biblioteca_nueva`.

## 4. Que dos pruebas permiten confirmar que los datos migraron sin perdidas?

1. Comparar la cantidad de registros de las tablas de origen y destino.
2. Comparar los valores de checksum de las tablas.


## 5. Si el destino estuviera en otro servidor, que paso adicional seria necesario?

Habria que copiar el archivo `biblioteca_migracion.sql` al otro servidor, crear ahí la base de destino e importar el archivo desde la terminal.


---

# Anexo

## Terminos y herramientas utilizadas

### MariaDB

Es el sistema gestor de bases de datos utilizado para crear, consultar y administrar la informacion.

### mariadb

Es el cliente de MariaDB que permite conectarse al servidor y ejecutar comandos SQL desde la terminal.

### mariadb-dump

Es una herramienta que permite exportar una base de datos a un archivo SQL para despues poder restaurarla o migrarla.

### `--single-transaction`

Es una opcion utilizada al hacer respaldos para obtener una copia consistente de los datos.

### Checksum

Es un valor que permite comparar el contenido de una tabla. Si el valor coincide entre origen y destino, ayuda a comprobar que los datos no cambiaron.

### Vista

Una vista es una consulta guardada que puede utilizarse como si fuera una tabla para consultar informacion.

### Clave foranea

Es una restriccion que relaciona una tabla con otra y ayuda a mantener la integridad de los datos.

### Integridad referencial

Es la regla que mantiene validas las relaciones entre las tablas. En este caso, un libro debe tener un autor existente.

### Terminal

Es la interfaz utilizada para ejecutar comandos de Linux y MariaDB sin utilizar una interfaz grafica.

---

# Evidencias

En esta seccion se deben colocar las capturas de pantalla obtenidas durante la practica.

Ejemplo:

```text

![Creacion de la carpeta utilizada](capturas/img1.png)

![Creacion de la base de datos](capturas/img2.png)

![Insertar los datos](capturas/img3.png)

![Crear una vista](capturas/img4.png)

![Registrar los datos del origen](capturas/img5.png)

![Crear un respaldo antes de migrar](capturas/img6.png)

![Exportar la base de datos](capturas/img7.png)

![Crear una nueva base de datos](capturas/img8.png)

![Importar la base de datos](capturas/img9.png)

![Comparar la cantidad de registros](capturas/img10.1.png)

![Verificar la vista](capturas/img10.2.png)

![Verificar la integridad referencial](capturas/img10.3.png)

![Verificar la estructura de la tabla](capturas/img10.4.png)

![Importar la base de datos](capturas/img9.png)

![Importar la base de datos](capturas/img9.png)




```


