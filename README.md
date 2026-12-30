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

- [Caso práctico](caso-practico/README.md): una academia inventada, de punta a punta.
- [Contenido del kit](docs/contenido.md): los 37 apartados por partes y las 19 pestañas de la hoja.
- [Plantillas](plantillas/): el [kit en Word](plantillas/kit_sgsi_iso27001.docx) y la [hoja de cálculo](plantillas/hoja_sgsi_iso27001.xlsx).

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

Xavier Margalef · Consultor GRC · [LinkedIn](https://www.linkedin.com/in/xaviermargaleftech/) · [otros proyectos](https://github.com/margalefxr)

Lo preparé en diciembre de 2026 a partir de lo aprendido coordinando la fase documental de un SGSI. El método y las plantillas son míos y no contienen información de ninguna organización.

## Licencia

[CC BY-NC-SA 4.0](LICENSE): puedes usarlo y adaptarlo citando la fuente, sin fines comerciales y compartiendo las mejoras con la misma licencia.
