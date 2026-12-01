# Auditoría de diagramas Mermaid

**Validación:** vista previa Markdown de Visual Studio Code, 30 de noviembre de
2026.

Se revisaron **14 bloques Mermaid en 10 archivos Markdown**. Los 14 renderizan
sin error en la vista previa después de corregir el diagrama de secuencia de
HU-02.

| Archivo | Bloques | Tipos principales | Resultado |
|---|---:|---|---|
| [README.md](../README.md) | 1 | `gitGraph` | Renderiza |
| [documentacion-integral-agrovalle.md](documentacion-integral-agrovalle.md) | 5 | `flowchart`, `erDiagram`, `sequenceDiagram` | Renderizan |
| [sprint-3-historias-5-y-6.md](sprint-3-historias-5-y-6.md) | 1 | `flowchart` | Renderiza |
| [sprint-4-historias-7-y-8.md](sprint-4-historias-7-y-8.md) | 1 | `flowchart` | Renderiza |
| [sprint-5-historias-9-y-10.md](sprint-5-historias-9-y-10.md) | 1 | `flowchart` | Renderiza |
| [arquitectura-mvc-gof.md](diseno/arquitectura-mvc-gof.md) | 1 | `flowchart` | Renderiza |
| [diagrama-er-chen.md](diseno/diagrama-er-chen.md) | 1 | `flowchart` | Renderiza |
| [diagrama-secuencia-hu02-publicacion.md](diseno/diagrama-secuencia-hu02-publicacion.md) | 1 | `sequenceDiagram` | Corregido; renderiza |
| [implementacion-observer.md](diseno/implementacion-observer.md) | 1 | `sequenceDiagram` | Renderiza |
| [modelo-datos-der.md](diseno/modelo-datos-der.md) | 1 | `erDiagram` | Renderiza |

## Corrección aplicada

La secuencia de HU-02 desactivaba al participante `Filtro` en las dos ramas de
un bloque `alt`. El renderizador procesaba las ramas en secuencia y reportaba
`Trying to inactivate an inactive participant (Filtro)`. La desactivación ahora
ocurre una sola vez después del bloque `alt`, cuando ambas ramas han terminado.

La validación cubre los bloques Mermaid escritos en Markdown del repositorio;
los diagramas PNG y SVG son imágenes estáticas y no se validan como Mermaid.
Esta comprobación verifica el renderizado, no certifica que todos los tipos sean
UML: `flowchart`, `gitGraph` y `erDiagram` no son notación UML formal. Los bloques
`sequenceDiagram` sí representan diagramas de secuencia UML.
