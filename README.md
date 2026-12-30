# SGSI ISO/IEC 27001:2022: caso práctico y kit

Cómo se documenta un sistema de gestión de seguridad de la información (SGSI, en inglés ISMS) según ISO/IEC 27001:2022. Y, sobre todo, cómo se decide: qué riesgos se tratan, cuáles se aceptan, cuánto cuesta y qué controles quedan fuera.

- **Qué hice yo:** el método, las plantillas, la hoja de cálculo y el caso práctico, en diciembre de 2026.
- **Cómo comprobarlo:** abre el caso práctico y sigue cualquier riesgo hasta su control y su coste. La hoja calcula los niveles sola.
- **Aviso:** la organización del caso es inventada. No es la documentación de ninguna empresa real.

## Empieza por aquí: el caso práctico

**[Caso práctico: el SGSI de una academia de idiomas](caso-practico/README.md)**. Una organización inventada de 25 personas, de punta a punta:

- 8 activos valorados con MAGERIT v3 y 10 riesgos puntuados con lo que hay hoy.
- Para cada riesgo, la medida elegida, su coste, la alternativa descartada y el motivo.
- Un riesgo alto que la dirección acepta por escrito, y por qué es mejor que fingir que un contrato lo baja.
- Extracto de la declaración de aplicabilidad (SoA: los 93 controles, cada uno con su motivo). Incluye controles excluidos y otros en versión ligera.
- Coste total del primer año (200 € y unas 20 horas) y cómo se medirá si funciona.

## Lo que hay detrás: el kit

Un documento Word con 37 apartados y una hoja de cálculo de 19 pestañas, para hacer lo mismo en cualquier organización pequeña. La idea central: cada control elegido se sigue hacia atrás hasta un riesgo y un activo. Y hacia delante, hasta una medida y una prueba con fecha. La hoja avisa cuando falta un eslabón.

> *English summary: a worked ISO/IEC 27001:2022 case (a fictitious 25-person language school: asset valuation, 10 scored risks, treatment options with costs and rejected alternatives, a documented residual-risk acceptance, SoA exclusions with rationale) plus the method behind it: a 37-section template guide and a 19-tab workbook with a traceability tab that flags broken context → asset → risk → control → evidence chains. Spanish. All data is fictitious; no text of the standard is reproduced.*

## El hilo conductor

```mermaid
flowchart LR
    A[Contexto y<br/>partes interesadas] --> B[Alcance]
    B --> C[Activos]
    C --> D[Riesgos]
    D --> E[Declaración de<br/>aplicabilidad]
    E --> F[Plan de<br/>tratamiento]
    F --> G[Pruebas]
    G --> H[Evaluación<br/>y mejora]
    H -. cambia .-> D
```

Cada paso usa lo que sale del anterior y tiene una pregunta de control. Por ejemplo, en riesgos: *¿algún activo crítico no tiene ningún riesgo?* En la declaración de aplicabilidad: *¿cada control elegido apunta a un riesgo o a una obligación?* La [cadena de ejemplo](docs/ejemplo-cadena-completa.md) recorre un riesgo del caso eslabón a eslabón.

## Qué hay dentro

| Parte | Apartados | Para qué sirve |
|---|---|---|
| [Cómo se trabaja](docs/01-como-se-trabaja.md) | 1 a 5 | Encargo, método por fases, hilo conductor, plan de ocho semanas, reparto de papeles y guía de estilo |
| [Orden y documentos](docs/02-orden-y-documentos.md) | 6 a 8 | Carpetas por cláusula, codificación (POL, MET, PRO, PLA, REG, INF, ACT), apartados mínimos y control documental |
| [Plantillas del SGSI](docs/03-plantillas-sgsi.md) | 9 a 22 | Contexto, alcance, política, políticas por temas, funciones, método de riesgos, plan de tratamiento, objetivos, personas, operación y proveedores, copias y continuidad, incidentes, protección de datos y requisitos legales (RGPD, NIS2, ENS) |
| [Comprobar y mejorar](docs/04-comprobar-y-mejorar.md) | 23 a 28 | Indicadores, programa de auditoría interna, listas de comprobación de auditor en dos etapas, revisión por la dirección y no conformidades |
| [Contarlo y cerrarlo](docs/05-contarlo-y-cerrarlo.md) | 29 a 35 | Actas y decisiones, informe y resumen de una página con semáforo, presentación para directivos, confidencialidad, salida de personas y entrega con huella SHA-256 |
| [Extras](docs/06-extras.md) | 36 y 37 | Instrucciones para trabajar con un asistente de IA sin inventar datos, y glosario en castellano y catalán |

Los ficheros para trabajar están en [`plantillas/`](plantillas/): el [kit en Word](plantillas/kit_sgsi_iso27001.docx) y la [hoja de cálculo](plantillas/hoja_sgsi_iso27001.xlsx).

## La hoja de cálculo

| Pestaña | Qué lleva |
|---|---|
| Panel | Recuento automático de riesgos por nivel, estado de los controles, carencias, decisiones, horas e hilos completos |
| Semanas | Plan orientativo de ocho semanas para la fase documental |
| Documentos | Índice maestro con código, cláusula, carpeta, versión, estado y próxima revisión |
| Activos | Inventario con valoración en cinco dimensiones (MAGERIT v3); la importancia se calcula sola |
| Riesgos | Probabilidad × impacto de 1 a 5, nivel automático, tratamiento, controles, riesgo previsto y dueño |
| SoA | Los 93 controles del Anexo A, cada uno con una explicación propia, motivo de inclusión o exclusión, estado y prueba |
| Hilo | Una línea por cadena asunto → activo → riesgo → control → medida → prueba, con aviso del primer eslabón que falta |
| Carencias, Decisiones, Plan, Horas | Registro de lo que falta, decisiones para la dirección con coste y alternativa, tareas y horas con su prueba |
| Proveedores, Indicadores | Proveedores con contrato de encargado y salida; indicadores con meta, frecuencia y decisión tomada |
| Auditoría | Preguntas propias por cláusula y del Anexo A, con dónde buscar la prueba |
| Semáforo, Calendario | Resumen en colores para la dirección y periodicidad de revisiones |
| Cierre, Duplicados | Lista de entrega y borrado, y control de copias y versiones repetidas |

## Reglas que sigue el kit

1. Un solo sitio para cada dato: el índice manda sobre las versiones y la hoja sobre tareas, riesgos y horas.
2. Un documento sin firma es un borrador.
3. No se inventan registros con fecha pasada. Lo que no se hizo se apunta como carencia.
4. Se separan tres cosas que suelen mezclarse: no conformidad, fallo técnico y riesgo de negocio.
5. Quien documenta no cambia sistemas en producción.
6. Las decisiones son de la dirección, y se le llevan con coste, plazo y qué pasa si no se hace.

## Marcos de referencia

Revisados en diciembre de 2026.

- ISO/IEC 27001:2022 con la enmienda 1:2024, que añade el cambio climático al contexto. Cláusulas 4 a 10 y Anexo A.
- ISO/IEC 27002:2022, para interpretar los controles.
- ISO/IEC 27005:2022, para riesgos por escenarios.
- MAGERIT v3, para valorar activos.
- RGPD y LOPDGDD.
- NIS2 y Esquema Nacional de Seguridad (ENS, RD 311/2022), como análisis de aplicabilidad.

## Lo que no es

- **No es la norma.** Los requisitos se citan por su número con una explicación propia. Para trabajar hace falta tener la norma comprada.
- **No es la documentación de ninguna organización.** «Empresa Ejemplo, S.L.» es una academia de idiomas inventada; sus datos y costes son ficticios y orientativos.
- **No certifica.** Prepara la documentación; la certificación la da una entidad acreditada después de auditar.
- **No es asesoramiento legal.** Las partes legales son listas de comprobación.

## Cómo usarlo

1. Descarga la carpeta `plantillas/` y borra las filas de ejemplo (grises, en cursiva, con ID que empieza por `EJ`).
2. Sigue el orden de la hoja: Semanas, Documentos, Activos, Riesgos, SoA, Hilo, Carencias, Decisiones y Plan.
3. Rellena cada documento del Word con lo que sale de la hoja, cambiando lo que va entre corchetes.
4. Antes de entregar, revisa cinco hilos completos con alguien que no los haya escrito.

## Autor

Xavier Margalef · GRC Analyst · [LinkedIn](https://www.linkedin.com/in/xaviermargaleftech/) · [otros proyectos](https://github.com/margalefxr)

Lo preparé en diciembre de 2026 a partir de lo aprendido coordinando la fase documental de un SGSI. El método y las plantillas son míos y no contienen información de ninguna organización.

## Licencia

[CC BY-NC-SA 4.0](LICENSE): puedes usarlo y adaptarlo citando la fuente, sin fines comerciales y compartiendo las mejoras con la misma licencia.
