# CSV export

The deliverable is one CSV. Spreadsheet tools and later weekly diffs both read it.

## Header (exact, in this order)

```
Palabra clave,Posición,Impresiones,Clics,URL de la página objetivo,Recomendación de contenido,Contenido sugerido,Prioridad
```

| Column | Content |
|---|---|
| Palabra clave | Head query of the cluster, as GSC spelled it |
| Posición | Average position of that head query |
| Impresiones | Impressions of that head query in the window. Cluster totals go in the recommendation, not in this cell |
| Clics | Clicks of that head query |
| URL de la página objetivo | Canonical URL chosen in Step 5 |
| Recomendación de contenido | What to change, including cluster mates and any cannibalization pair |
| Contenido sugerido | The H2, table or opening block to add. Specific enough to brief a writer |
| Prioridad | `Alta`, `Media` or `Baja` |

Quote fields that contain commas. UTF-8. No BOM.

## Grain

One row per opportunity, after grouping by canonical URL. Query variants (`grok bot`, `grokbot`, `grok bot que es`) collapse into the head-query row. Dumping one row per variant recreates the cannibalization this skill exists to stop.

## What does not belong in the CSV

- A query whose HTML was not fetched.
- A second row that proposes a new URL for a variant of a query already assigned.
- A recommendation copied from last week's CSV without a new HTML fetch.

## CTR top 10 header (exact, in this order)

Used only when the CTR top 10 mode ran. Do not mix these columns into the striking-distance file.

```
URL,Posición,Impresiones,Clics,CTR,Title actual,Meta actual,Title propuesto,Meta propuesta
```

One row per canonical URL. `Title actual` and `Meta actual` are quoted from the live HTML. The two proposed columns are labelled proposals.
