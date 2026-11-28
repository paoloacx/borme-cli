# borme

Consulta desde el terminal el Boletín Oficial del Registro Mercantil, usando la
API de datos abiertos del BOE. Sin claves, sin registro y sin dependencias.

El BORME publica cada día laborable los actos inscritos en los registros
mercantiles (constituciones, cambios de administradores, ampliaciones de
capital, disoluciones) y los anuncios de sociedades (convocatorias de juntas,
fusiones, escisiones, cesiones). Esta herramienta sirve para ver qué se publicó
un día, filtrar por provincia y buscar una sociedad.

## Requisitos

- Python 3.9 o superior. Usa solo la biblioteca estándar.
- Conexión a internet.

## Instalación

```sh
git clone https://github.com/paoloacx/borme-cli.git
cd borme-cli
./borme --help
```

Para tenerlo en el PATH:

```sh
cp borme ~/.local/bin/borme
chmod +x ~/.local/bin/borme
```

## Comandos

### `borme dia [FECHA]`

Lista los documentos publicados un día. Sin fecha usa el último día con boletín,
saltando fines de semana y festivos.

```sh
$ borme dia --limite 6
no hay BORME de hoy; se usa el 2026-11-27
BORME del 2026-11-27: 87 documentos
las url de cada documento van con --csv o --json
id                   apartado  nombre
BORME-A-2026-228-01            ARABA/ÁLAVA
BORME-A-2026-228-03            ALICANTE/ALACANT
BORME-A-2026-228-06            BADAJOZ
BORME-A-2026-228-07            ILLES BALEARS
BORME-A-2026-228-08            BARCELONA
BORME-A-2026-228-09            BURGOS
```

Cada documento corresponde a una provincia en la sección de actos inscritos, o a
un anuncio de sociedad. Se puede limitar por sección y por provincia:

```sh
$ borme dia 2026-11-27 --seccion A --provincia madrid
BORME del 2026-11-27: 1 documento
las url de cada documento van con --csv o --json
id                   apartado  nombre
BORME-A-2026-228-28            MADRID
```

`--seccion` acepta `A` (actos inscritos, un documento por provincia) y `C`
(anuncios y avisos legales, un documento por sociedad).

### `borme buscar TEXTO`

Busca una sociedad por nombre en los anuncios. No distingue acentos ni
mayúsculas. Sin rango de fechas, mira el último día publicado.

```sh
$ borme buscar "arbarin"
no hay BORME de hoy; se usa el 2026-11-27
1 día laborable, del 2026-11-27 al 2026-11-27; sección C
1 coincidencia
fecha       sec  provincia  nombre               id
2026-11-27  C               ARBARIN SICAV, S.A.  BORME-C-2026-6390
```

Con `--desde` y `--hasta` recorre un periodo. Los sábados y domingos no se
consultan, porque no hay boletín.

```sh
$ borme buscar "s.l." --desde 2026-11-25 --hasta 2026-11-27 --limite 4
3 días laborables, del 2026-11-25 al 2026-11-27; sección C
67 coincidencias
fecha       sec  provincia  nombre                                            id
2026-11-25  C               AISLAMIENTOS PAIS, S.L.                           BORME-C-2026-6344
2026-11-25  C               ARADEPOR S.L. (SOCIEDAD ABSORBENTE) JAMONES BUJ…  BORME-C-2026-6325
2026-11-25  C               ASEPYME BCN, S.A.P. (SOCIEDAD ESCINDIDA) RUSSEL…  BORME-C-2026-6337
2026-11-25  C               BADINOTTI SERVICES, S.L. (SOCIEDAD ABSORBENTE) …  BORME-C-2026-6326
```

#### Buscar en los actos inscritos: `--actos`

Los nombres de las sociedades que inscribieron actos no están en el sumario:
están dentro del documento de cada provincia. `--actos` abre esos documentos y
busca en su texto. Es más lento, porque son unas 50 descargas por día.

```sh
$ borme buscar "lapuebla" --actos --seccion A --desde 2026-11-27
1 día laborable, del 2026-11-27 al 2026-11-27; sección A
1 coincidencia
el acto completo de cada sociedad va con --csv o --json
fecha       sec  provincia    nombre                                   detalle                                   id
2026-11-27  A    ARABA/ÁLAVA  536387 - LAPUEBLA PROMOCION SOLAR, S.L.  Modificaciones estatutarias. Artículo d…  BORME-A-2026-228-01
```

## Filtros y opciones comunes

| Opción | Para qué |
| --- | --- |
| `--seccion A\|C` | A = actos inscritos, C = anuncios (por defecto en `buscar`) |
| `--provincia TEXTO` | limita a una provincia (solo en la sección A) |
| `--desde`, `--hasta` | rango de fechas, `2026-11-27` o `20261127` |
| `--actos` | busca dentro de los documentos de la sección A |
| `--limite N` | recorta el número de filas (0 o sin valor: todas) |

## `--json` y `--csv`

Los dos comandos aceptan `--json` o `--csv`, con las mismas ocho columnas:
`fecha`, `seccion`, `apartado`, `provincia`, `id`, `nombre`, `detalle`, `url`.
En `dia` el campo `detalle` va vacío; en `buscar --actos` lleva el texto del acto
inscrito.

```sh
$ borme dia 2026-11-27 --seccion C --limite 2 --json
[
  {
    "fecha": "2026-11-27",
    "seccion": "C",
    "apartado": "CONVOCATORIAS DE JUNTAS",
    "provincia": "",
    "id": "BORME-C-2026-6390",
    "nombre": "ARBARIN SICAV, S.A.",
    "detalle": "",
    "url": "https://www.boe.es/borme/dias/2026/11/27/pdfs/BORME-C-2026-6390.pdf"
  },
  {
    "fecha": "2026-11-27",
    "seccion": "C",
    "apartado": "CONVOCATORIAS DE JUNTAS",
    "provincia": "",
    "id": "BORME-C-2026-6391",
    "nombre": "AUSTRAL CAPITAL SIL, S.A.",
    "detalle": "",
    "url": "https://www.boe.es/borme/dias/2026/11/27/pdfs/BORME-C-2026-6391.pdf"
  }
]
```

```sh
$ borme dia 2026-11-27 --seccion C --limite 2 --csv
fecha,seccion,apartado,provincia,id,nombre,detalle,url
2026-11-27,C,CONVOCATORIAS DE JUNTAS,,BORME-C-2026-6390,"ARBARIN SICAV, S.A.",,https://www.boe.es/borme/dias/2026/11/27/pdfs/BORME-C-2026-6390.pdf
2026-11-27,C,CONVOCATORIAS DE JUNTAS,,BORME-C-2026-6391,"AUSTRAL CAPITAL SIL, S.A.",,https://www.boe.es/borme/dias/2026/11/27/pdfs/BORME-C-2026-6391.pdf
```

En texto, la salida es una tabla recortada para que quepa en la terminal, y las
url quedan solo en JSON y CSV.

## Códigos de salida

| Código | Significado |
| --- | --- |
| 0 | Bien |
| 1 | No hay boletín ese día o no hay coincidencias |
| 2 | Error de uso, de red o de la API |
| 130 | Interrumpido con Ctrl-C |

## Qué hay detrás

Se usan dos puntos del BOE:

- Sumario del día: `https://www.boe.es/datosabiertos/api/borme/sumario/AAAAMMDD`
- Documento: `https://www.boe.es/diario_borme/xml.php?id=BORME-A-2026-228-28`

Detalles que condicionan el código:

- **Exige cabecera `Accept`.** Sin `application/json` o `application/xml`, la API
  responde 400 con "No soportado ningún mime type de la cabecera Accept".
- **Un día por petición.** No hay parámetro de rango: para un periodo se consulta
  día a día, saltando los que responden 404.
- **El 404 llega en XML** aunque se pida JSON, así que hay que mirar el código de
  estado y no el tipo de contenido.
- **Los elementos únicos vienen como objeto.** Si un apartado tiene un solo
  anuncio, la API devuelve un diccionario en vez de una lista y hay que
  normalizarlo.
- **Cobertura desde el 2 de enero de 2009.** Antes de esa fecha el BORME no está
  en línea y la API responde 404.
- **Los nombres de sociedad de los actos inscritos son texto.** En el documento
  de cada provincia vienen como párrafos `class="articulo"` del tipo
  "536385 - ABRASIVOS MANHATTAN SA.", seguidos de los actos. No hay campos
  estructurados por empresa.

## Limitaciones

- Buscar en los actos inscritos de un mes completo son unas 1.100 descargas y
  tarda varios minutos. Para eso conviene `--provincia`.
- El sumario no trae CIF ni datos de domicilio: solo el nombre y el enlace al
  documento.
- No hay caché ni copia local: cada consulta va al BOE.
- Las sociedades se buscan por nombre, no por CIF, porque el CIF no aparece en el
  sumario.

## Licencia

MIT. El texto completo está en [LICENSE](LICENSE).
