# Precio de la luz en España (PVPC) · Power BI + API de Red Eléctrica

Cuadro de mando en Power BI que se conecta a la **API pública de Red Eléctrica de España (REE)**
y muestra el precio de la luz para consumidores domésticos (tarifa regulada **PVPC**) hora a hora.

![Cuadro de mando](captura.png)

## Qué muestra

- **Tarjetas:** precio medio, máximo y mínimo (€/kWh) y la hora del día con el precio medio más bajo.
- **Precio medio diario:** evolución día a día.
- **Precio medio por hora del día:** de 0 a 23 h, coloreado de verde (barato) a rojo (caro).
- **Mapa de calor por día de la semana y hora:** para ver de un vistazo las franjas más caras y más baratas.
- **Versión para móvil** con las tarjetas y los gráficos principales.

## Cómo usarlo

1. Descarga el archivo **`precio-luz-ree.pbix`**: pulsa sobre él aquí en GitHub y después en el botón
   **Download raw file** (icono de descarga, arriba a la derecha).
2. Ábrelo con **Power BI Desktop** (gratuito, disponible en Microsoft Store para Windows).
3. Pulsa **Inicio → Actualizar**. El panel descarga los datos de la API en ese momento y muestra
   **los últimos 28 días, hoy y mañana** (REE publica el precio del día siguiente hacia las 20:30).
4. Si Power BI pregunta cómo conectarse a la API, elige **Anónimo**: no hace falta registro ni clave.

> Sin pulsar _Actualizar_, verás los datos guardados el día en que se subió el archivo.

## La API

- Proveedor: Red Eléctrica de España, API REData — [documentación](https://www.ree.es/es/datos/apidatos).
- Gratuita, sin registro ni clave.
- Petición utilizada (ejemplo):

  ```
  https://apidatos.ree.es/es/datos/mercados/precios-mercados-tiempo-real?start_date=2026-11-17T00:00&end_date=2026-12-16T23:59&time_trunc=hour
  ```

- La respuesta es un JSON con dos series en `included`: **PVPC** y **Precio mercado spot**.
  Cada valor llega en €/MWh, con su fecha y hora.
- Límite: con datos por horas, como máximo unos 30 días por petición.

## Cómo está hecho

### Power Query (M)

Las fechas se calculan a partir del día de hoy, así que el panel siempre pide el último mes.
La URL se pasa con `RelativePath` y `Query` para que la consulta se pueda actualizar también en el servicio de Power BI.

```powerquery
let
    Hoy = Date.From(DateTime.LocalNow()),
    Inicio = Date.AddDays(Hoy, -28),
    Fin = Date.AddDays(Hoy, 1),
    Origen = Json.Document(Web.Contents("https://apidatos.ree.es", [
        RelativePath = "es/datos/mercados/precios-mercados-tiempo-real",
        Query = [
            start_date = Date.ToText(Inicio, [Format = "yyyy-MM-dd"]) & "T00:00",
            end_date = Date.ToText(Fin, [Format = "yyyy-MM-dd"]) & "T23:59",
            time_trunc = "hour"
        ]
    ])),
    Series = Origen[included],
    PVPC = List.First(List.Select(Series, each _[attributes][title] = "PVPC")),
    Valores = Table.FromRecords(PVPC[attributes][values]),
    Columnas = Table.SelectColumns(Valores, {"datetime", "value"}),
    ConFecha = Table.AddColumn(Columnas, "FechaHora", each DateTimeZone.RemoveZone(DateTimeZone.FromText([datetime])), type datetime),
    Precio = Table.AddColumn(ConFecha, "Precio €/kWh", each [value] / 1000, type number),
    Fecha = Table.AddColumn(Precio, "Fecha", each DateTime.Date([FechaHora]), type date),
    Hora = Table.AddColumn(Fecha, "Hora", each Time.Hour([FechaHora]), Int64.Type),
    DiaSemana = Table.AddColumn(Hora, "Día", each Date.DayOfWeekName([Fecha], "es-ES"), type text),
    Final = Table.SelectColumns(DiaSemana, {"FechaHora", "Fecha", "Hora", "Día", "Precio €/kWh"})
in
    Final
```

### Medidas DAX

(Con la configuración regional de España, los argumentos se separan con `;`.)

```dax
Precio medio = AVERAGE(PreciosLuz[Precio €/kWh])
Precio mínimo = MIN(PreciosLuz[Precio €/kWh])
Precio máximo = MAX(PreciosLuz[Precio €/kWh])

Hora más barata =
VAR t = ADDCOLUMNS(VALUES(PreciosLuz[Hora]); "@p"; [Precio medio])
RETURN MINX(TOPN(1; t; [@p]; ASC); PreciosLuz[Hora])

Periodo = FORMAT(MIN(PreciosLuz[Fecha]); "dd/MM/yyyy") & " - " & FORMAT(MAX(PreciosLuz[Fecha]); "dd/MM/yyyy")
```

Columna calculada para ordenar los días de lunes a domingo:

```dax
Nº día = WEEKDAY(PreciosLuz[Fecha]; 2)
```

## Tecnologías

Power BI Desktop · Power Query (M) · DAX · API REST (JSON)

## Autor

David Docampo · [GitHub](https://github.com/dtdavid)

Datos: Red Eléctrica de España (REE). Proyecto personal sin relación con REE.

## Licencia

        MIT © 2026 David Docampo. Los datos son de Red Eléctrica de España y se rigen por sus condiciones.
