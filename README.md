# Física-Computacional

Compendio de **scripts básicos de Bash scripting**, hechos como práctica
introductoria de la parte de shell y línea de comandos de Unix. Cada script ejercita una herramienta distinta de la
terminal: generación de datos, concatenación de archivos y filtrado de texto con
`grep`, `awk` y `sed`.

## Scripts

### Generación y manejo de archivos de datos
- `random.sh` — genera 10 números aleatorios usando la variable `$RANDOM` de Bash.
- `maker.sh` — ejecuta `random.sh` 100 veces, junta la salida en un archivo `rand_N.dat` y lo limpia con `sed` (elimina encabezados, líneas vacías y valores negativos). Recibe el índice `N` como argumento.
- `conc.sh` — concatena los archivos `rand_0.dat` … `rand_4.dat` en un único `joint.dat`.

### Búsqueda y filtrado de texto
- `count.sh` — filtra con `grep` las líneas que empiezan por "J" de un CSV de usuarios y cuenta cuántas hay con `wc -l`.
- `search.sh` — encadena varios `grep` para filtrar usuarios de un CSV por nombre, dominio (`.org`) y empresa ("Ad Astra").
- `searchjp.sh` — variante del anterior que busca dos nombres (James y Paul) y aplica filtros adicionales.
- `replace.sh` — usa `awk` para reemplazar "mastercard" por "Mastercard" en un CSV.

## Datos

Los archivos `usuarios.csv`, `usuarios_copia.csv` y `names.csv` son los datos de
práctica sobre los que operan los scripts de filtrado.

## Uso

```bash
chmod +x *.sh
./random.sh
./maker.sh 0
```

**Nota:** algunos scripts (`count.sh`, `search.sh`, `searchjp.sh`) usan rutas
fijas del tipo `~/Fisica_Computacional/Tareas/...`, por lo que están pensados
para correr dentro de esa estructura de carpetas y no son portables tal cual a
otra máquina.
