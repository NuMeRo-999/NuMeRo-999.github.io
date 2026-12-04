# Licitaciones TIC del 24-11-2026 (PLACSP)

Resultado del reto práctico de Impulsax: reunir las licitaciones publicadas
en España el **24 de noviembre de 2026** sobre desarrollo web, software e IA,
con valor estimado **inferior a 70.000 € (sin IVA)**, y extraer de sus pliegos
(PCAP y PPT) los datos clave.

**Ver el resultado:** [enlace a GitHub Pages]

## Qué hay aquí

- `index.html`: informe navegable con una ficha por licitación.
- `licitaciones_2026-11-24.json`: datos completos, con documento y página de cada dato.
- `irrelevantes_2026-11-24.csv`: licitaciones descartadas y motivo.
- `diagnostico_2026-11-24.json`: recuento de entradas procesadas.
- `licitaciones_placsp.py`: script de extracción (versión 2.0-local).

## Qué se hizo

1. Se leyó el fichero de datos abiertos de PLACSP (60.554 entradas procesadas).
2. Se quedaron las licitaciones cuyo **primer anuncio** es del 24-11-2026.
3. Se filtró por código de clasificación (CPV) del ámbito TIC e importe.
4. De cada candidata se leyeron los pliegos para sacar: qué piden, importe,
   duración y prórrogas, forma de pago, criterios de adjudicación, fórmula del
   precio, baja temeraria, y plazo y lugar de presentación.

Cada dato indica de qué documento y página sale. Si no se encontró,
figura como **"no consta"**.

## Resultado

7 candidatas y 54 descartadas (42 por código genérico sin relación con
software, 11 por importe y 1 descartada a mano).

| Expediente | Órgano | Objeto | Valor estimado | Estado |
|---|---|---|---|---|
| 2026-065 | Calviá 2000 | (ver ficha) | 60.450 € | Completo |
| 2026000129/SERV/HAC | Ayto. de Burgos | Mantenimiento de software de control de presencia y firma biométrica (2 lotes) | 42.000 € | Parcial |
| 2026CONTRA000112 | Ayto. de Antequera | 3 licencias Autodesk AEC Collection, 3 años | 33.600 € | Parcial |
| 310/26 | Ayto. de Santander | Licencias DocuWare y bolsa de horas | 23.170 € | Parcial |
| 26/ANT/59252 | Universidad de Sevilla | Licencia ChemDraw con mantenimiento | 21.098 € | Parcial |
| LIC_000014/2026 | Servicios Informáticos de Menorca | Equipos informáticos y AutoCAD LT (7 lotes) | 15.185,56 € | Dudosa |
| S-04790-2026 | RTVE | Internet y firewall, corresponsalía de Londres | 2.434,30 € | Dudosa |

- **Completo:** criterios con suma 100, fórmula, duración, prórrogas y cierre.
- **Parcial:** falta algún dato o documento.
- **Dudosa:** el objeto no es claramente software, web o IA.

## Limitaciones conocidas

- **Sevilla y Santander:** el PCAP es una plantilla que remite a anexos o al
  Cuadro de características, que no se procesaron. Faltan duración, prórrogas
  y criterios.
- **Fecha de cierre:** viene del fichero de datos abiertos y no está
  verificada en cada pliego.
- **Discrepancias:** el script todavía no las marca solas. Detectadas a mano,
  por ejemplo un importe con dos cifras distintas en el pliego de Burgos
  (30.942 € frente a 30.492 €).
- **Pliego en catalán (Menorca):** se amplió el vocabulario, pero conviene
  revisarlo.
- **Londres:** el importe está en libras y el fichero lo convierte a euros.
- Las candidatas dudosas se mantienen para que se vea el criterio de descarte.

## Cómo se usó la IA

Claude para escribir y corregir el script; revisión manual de los resultados
contra los PDF; y vuelta a la IA para arreglar los fallos (criterios
duplicados, anexos sin leer, pliegos en catalán). Cuando un dato no estaba
claro se dejó marcado en lugar de rellenarlo.

## Próximos pasos

- Tarea diaria que descargue los datos del día anterior y avise por correo.
- Leer los anexos y el Cuadro de características.
- Comparar automáticamente fichero y pliego para marcar discrepancias.
- Añadir las plataformas autonómicas, empezando por las agregadas en PLACSP.

## Ejecución

    python licitaciones_placsp.py [argumentos]

(Indica aquí los argumentos que uses para ejecutarlo.)

## Fuente

Datos abiertos de la Plataforma de Contratación del Sector Público. Los
pliegos son documentos públicos de cada órgano de contratación.
