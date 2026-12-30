# SGSI ISO/IEC 27001:2022: caso práctico y kit

Un caso práctico y las plantillas para documentar un sistema de gestión de seguridad de la información (SGSI, en inglés ISMS) según ISO/IEC 27001:2022. Lo que más me interesaba enseñar son las decisiones: qué riesgos se tratan, cuáles se aceptan, cuánto cuesta cada medida y qué controles quedan fuera.

El método, las plantillas, la hoja de cálculo y el caso los hice yo en diciembre de 2026. La organización del caso es inventada.

## El caso práctico

[El SGSI de una academia de idiomas](caso-practico/README.md), una organización inventada de 25 personas. Tiene:

- 8 activos valorados con MAGERIT v3 y 10 riesgos puntuados con lo que hay hoy.
- Para cada riesgo, la medida elegida, su coste, la alternativa que descarté y por qué.
- Un riesgo alto (R05, fuga en el proveedor de la aplicación de matrículas) que la dirección acepta por escrito en vez de darlo por bajado con un contrato.
- Un extracto de la declaración de aplicabilidad (SoA) con controles excluidos y otros en versión ligera, cada uno con su motivo. Los 93 están en la hoja.
- El coste del primer año (200 € y unas 20 horas) y los indicadores para ver si funciona.

Si quieres comprobarlo, coge cualquier riesgo del caso y síguelo hasta su control y su coste. La hoja calcula los niveles sola.

## El kit

Un Word con 37 apartados y una hoja de cálculo de 19 pestañas para hacer lo mismo en cualquier organización pequeña. Cada control elegido tiene que apuntar a un riesgo y a un activo, y tener una medida y una prueba con fecha. La pestaña Hilo avisa cuando falta alguno de esos pasos.

> *English summary: a worked ISO/IEC 27001:2022 case (a fictitious 25-person language school: asset valuation, 10 scored risks, treatment options with costs and rejected alternatives, a documented residual-risk acceptance, SoA exclusions with rationale) plus the method behind it: a 37-section template guide and a 19-tab workbook with a traceability tab that flags broken context → asset → risk → control → evidence chains. Spanish. All data is fictitious; no text of the standard is reproduced.*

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

Cada paso tiene una pregunta de control. En riesgos, por ejemplo: *¿algún activo crítico no tiene ningún riesgo?* En la declaración de aplicabilidad: *¿cada control elegido apunta a un riesgo o a una obligación?* En [este ejemplo](docs/ejemplo-cadena-completa.md) sigo un riesgo del caso paso a paso.

- [Contenido del kit](docs/contenido.md): los 37 apartados por partes y las 19 pestañas de la hoja.
- [Plantillas](plantillas/): el [kit en Word](plantillas/kit_sgsi_iso27001.docx) y la [hoja de cálculo](plantillas/hoja_sgsi_iso27001.xlsx).

## Reglas que sigue el kit

1. Cada dato está en un solo sitio: el índice manda sobre las versiones y la hoja sobre tareas, riesgos y horas.
2. Un documento sin firma es un borrador.
3. No se inventan registros con fecha pasada. Lo que no se hizo se apunta como carencia.
4. No conformidad, fallo técnico y riesgo de negocio van en registros distintos.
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

## Avisos

Los requisitos de la norma se citan por su número con una explicación mía, así que para trabajar con el kit hace falta tener la norma. «Empresa Ejemplo, S.L.» es inventada, y sus datos y costes son orientativos. El kit prepara la documentación, pero la certificación la da una entidad acreditada después de auditar. Las partes legales son listas de comprobación y no sustituyen a un abogado.

## Cómo usarlo

1. Descarga la carpeta `plantillas/` y borra las filas de ejemplo (grises, en cursiva, con ID que empieza por `EJ`).
2. Sigue el orden de la hoja: Semanas, Documentos, Activos, Riesgos, SoA, Hilo, Carencias, Decisiones y Plan.
3. Rellena cada documento del Word con lo que sale de la hoja, cambiando lo que va entre corchetes.
4. Antes de entregar, revisa cinco cadenas completas con alguien que no las haya escrito.

## Autor

Xavier Margalef, consultor GRC. [LinkedIn](https://www.linkedin.com/in/xaviermargaleftech/) · [otros proyectos](https://github.com/margalefxr)

Lo preparé en diciembre de 2026 con lo que aprendí coordinando la fase documental de un SGSI. El método y las plantillas son míos y no llevan información de ninguna organización.

## Licencia

[CC BY-NC-SA 4.0](LICENSE): puedes usarlo y adaptarlo citando la fuente, sin fines comerciales y compartiendo los cambios con la misma licencia.
