# Get Next Line

*Este proyecto ha sido creado como parte del currículo de 42 por damagda.*

## Descripción

**Get Next Line** es una función en C que lee y devuelve una línea completa desde un descriptor de archivo (`fd`) cada vez que es llamada. Permite leer cualquier archivo o la entrada estándar (`stdin`) línea por línea, de forma eficiente y sin cargar el fichero entero en memoria.

- Devuelve la línea leída, incluyendo el `\n` final si existe.
- Devuelve `NULL` al llegar al final del archivo o si ocurre un error.
- El tamaño del buffer de lectura se configura en tiempo de compilación con `-D BUFFER_SIZE=n`.

### Archivos del proyecto

| Archivo | Contenido |
|---|---|
| `get_next_line.h` | Header con prototipos, includes y definición de `BUFFER_SIZE` |
| `get_next_line.c` | Función principal `get_next_line` y helpers estáticos |
| `get_next_line_utils.c` | Funciones auxiliares: `has_newline`, `extract_line`, `update_stash`, `stash_join`, `ft_strlen` |

## Instrucciones

### Compilación básica

```bash
cc -Wall -Werror -Wextra -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c
```

Puedes cambiar `42` por cualquier valor positivo. Si no se especifica `BUFFER_SIZE`, el valor por defecto definido en el header es `42`.

### Con Makefile

```bash
make                  # compila con BUFFER_SIZE=42 por defecto
make BUFFER=1         # compila con BUFFER_SIZE=1
make fclean           # limpia todos los objetos y el binario
make re               # recompila desde cero
```

### Uso en tu propio código

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int     fd;
    char    *line;

    fd = open("archivo.txt", O_RDONLY);
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

## Algoritmo

### Visión general

El algoritmo se apoya en dos variables estáticas dentro de `get_next_line`: un puntero `stash` que acumula los datos leídos entre llamadas, y `stash_len` que rastrea su longitud actual. Esto evita recalcular la longitud con `ft_strlen` en cada operación y permite un control preciso de la memoria.

### Flujo de ejecución

**1. Validación de entrada**
Antes de hacer nada, se comprueba que `fd >= 0` y que `BUFFER_SIZE > 0`. Si alguna condición falla, se libera el stash y se devuelve `NULL`.

**2. Lectura en chunks (`read_to_stash`)**
Se llama a `read()` repetidamente con un buffer temporal de tamaño `BUFFER_SIZE`. Cada chunk leído se concatena al stash mediante `stash_join`. El bucle se detiene en cuanto:
- Se detecta un `\n` en el stash (`has_newline`), o
- `read()` devuelve `0` (EOF).

Si `read()` devuelve `-1`, se limpia el stash y se devuelve `NULL`.

**3. Extracción de la línea (`extract_line`)**
Se recorre el stash hasta encontrar `\n` o `\0`. Se reserva memoria exacta para la línea (incluyendo el `\n` si existe) y se copia el contenido. El resultado es la cadena que se devolverá al usuario.

**4. Actualización del stash (`update_stash`)**
Una vez extraída la línea, se elimina del stash todo lo que ya se ha devuelto. El stash queda con el contenido que hay después del primer `\n`, listo para la siguiente llamada. Si no queda nada tras el `\n`, el stash se libera y queda a `NULL`.

### Gestión del tamaño con `stash_len`

A diferencia de versiones que recalculan la longitud del stash con `ft_strlen` en cada operación, este diseño mantiene `stash_len` actualizado en todo momento. Esto significa que `stash_join` puede copiar el stash existente usando la longitud ya conocida en lugar de recorrerlo desde cero, lo que es especialmente relevante con buffers grandes o archivos largos.

### Casos límite cubiertos

- Archivo sin `\n` al final: el último fragmento se devuelve igualmente al llegar a EOF.
- `BUFFER_SIZE = 1`: funciona correctamente leyendo byte a byte.
- `BUFFER_SIZE` muy grande: no hay problema, el stash crece dinámicamente.
- Llamada con `fd` inválido: se limpia el estado y se devuelve `NULL`.
- Fallo de `malloc` en cualquier punto: se libera toda la memoria reservada y se devuelve `NULL`.

### Por qué variable estática y no global

Una variable global es accesible desde cualquier parte del programa, rompe el encapsulamiento y está explícitamente prohibida en el proyecto. La variable estática local solo existe en el scope de `get_next_line` pero mantiene su valor entre llamadas, que es exactamente el comportamiento necesario.

## Recursos

- [man 2 read](https://man7.org/linux/man-pages/man2/read.2.html) — Documentación oficial de la syscall `read`.
- [man 3 malloc / free](https://man7.org/linux/man-pages/man3/malloc.3.html) — Gestión de memoria dinámica en C.
- [Static variables in C — GeeksForGeeks](https://www.geeksforgeeks.org/static-variables-in-c/) — Explicación de variables estáticas locales y su comportamiento entre llamadas.
- [File descriptors — Wikipedia](https://en.wikipedia.org/wiki/File_descriptor) — Concepto de descriptor de archivo y su uso en Unix.
- [Buffer overflow and memory management in C — cppreference](https://en.cppreference.com/w/c/memory) — Referencia sobre gestión de memoria dinámica.
- [How does the read() syscall work in C? — Stack Overflow](https://stackoverflow.com/questions/584142/what-does-read-do-when-it-reaches-end-of-file) — Comportamiento de `read()` al llegar a EOF.
- [Static local variables in C — Stack Overflow](https://stackoverflow.com/questions/572547/what-does-static-mean-in-c) — Explicación práctica del uso de `static` en funciones C.
- [How to properly free memory in C — Stack Overflow](https://stackoverflow.com/questions/1025589/setting-variable-to-null-after-free) — Buenas prácticas de liberación de memoria dinámica.
- [Difference between global and static variables — Stack Overflow](https://stackoverflow.com/questions/2271902/static-vs-global) — Diferencias de scope y ciclo de vida entre variables globales y estáticas locales.
