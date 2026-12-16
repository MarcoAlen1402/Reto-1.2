# Arquitectura de Biblioteca-FP

El programa está dividido en tres clases para separar interfaz, datos y lógica de negocio.

| Clase | Responsabilidad |
|---|---|
| `Main` | Leer opciones y mostrar resultados por consola. |
| `Libro` | Representar el ID, título, autor y prestatario mediante un record. |
| `Biblioteca` | Mantener el catálogo y gestionar las operaciones de alta, préstamo, devolución y baja. |

`Main` llama a los métodos de `Biblioteca`; esta clase utiliza un `LinkedHashMap<Integer, Libro>` para almacenar los libros y conservar el orden de inserción. Un libro está disponible cuando `prestatario` es `null`. Al prestar o devolver, se crea un nuevo record con el estado actualizado. El ID es secuencial y no se reutiliza durante una ejecución.

Los datos residen en RAM. Esta versión no implementa búsquedas, categorías, plazos de devolución ni persistencia en disco. Son posibilidades de mejora, no requisitos obligatorios: cada alumno debe imaginar tres mejoras propias para el Reto 1.2.

## Mejora v1.1: búsqueda de libros

### Objetivo
Permitir al usuario localizar libros del catálogo por título o por autor sin recorrer la lista completa.

### Requisitos
- Buscar por título y por autor, de forma independiente.
- La coincidencia es parcial: buscar "quijote" encuentra "Don Quijote de la Mancha".
- No distingue mayúsculas de minúsculas.
- Si no hay coincidencias, el resultado es una lista vacía.
- Una cadena `null` o vacía devuelve una lista vacía, sin lanzar excepciones.
- Los resultados mantienen el orden de inserción del catálogo.

### Archivos afectados
| Archivo | Cambio |
|---|---|
| `Biblioteca.java` | Nuevos métodos de búsqueda. |
| `Main.java` | Nueva opción "Buscar libro" en el menú. |
| `BibliotecaTest.java` | Pruebas de búsqueda (Issue de TEST). |

### Diseño
`Biblioteca` recorre `libros.values()` y compara el texto buscado con el título o el autor de cada `Libro`, ambos convertidos a minúsculas, usando `contains`. Los coincidentes se guardan en una lista en el orden en que se recorren, que es el de inserción gracias al `LinkedHashMap`. `Main` solo lee el texto, llama al método y muestra el resultado, sin lógica de búsqueda.

| Método | Parámetro | Devuelve |
|---|---|---|
| `buscarPorTitulo(String texto)` | Texto a buscar en el título. | `List<Libro>` |
| `buscarPorAutor(String texto)` | Texto a buscar en el autor. | `List<Libro>` |

### Ejemplos
| Búsqueda | Catálogo | Resultado esperado |
|---|---|---|
| `buscarPorTitulo("quijote")` | "Don Quijote de la Mancha" | 1 libro |
| `buscarPorTitulo("QUIJOTE")` | "Don Quijote de la Mancha" | 1 libro |
| `buscarPorAutor("cervan")` | autor "Miguel de Cervantes" | 1 libro |
| `buscarPorTitulo("zzz")` | cualquiera | lista vacía |
| `buscarPorTitulo("")` | cualquiera | lista vacía |
holis
arbol

hola
adios
