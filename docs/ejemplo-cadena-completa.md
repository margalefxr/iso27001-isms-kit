# Ejemplo: una cadena completa

[← Volver al README](../README.md)

Así se ve el hilo conductor con datos. La organización es inventada: «Empresa Ejemplo, S.L.», una academia de idiomas con una sola sede. Todo lo que sale aquí está también en las filas de ejemplo de la [hoja](../plantillas/hoja_sgsi_iso27001.xlsx).

Lo que mira un auditor es esto: coger un control cualquiera y poder ir hacia atrás hasta el motivo y hacia delante hasta la prueba.

## La cadena, eslabón a eslabón

| Eslabón | Contenido | Pestaña de la hoja | Pregunta de control |
|---|---|---|---|
| Contexto | Las familias pueden pedir ver los exámenes durante el curso | (documento de contexto) | ¿Este asunto llega a algún riesgo, objetivo o requisito? |
| Activo | EJ-03, exámenes corregidos en papel. Dueño: profesorado. Integridad 4 de 5 | Activos | ¿Tiene dueño e importancia? |
| Riesgo | EJ-R2, una gotera estropea los exámenes porque el armario está bajo una tubería. Probabilidad 2 × impacto 4 = 8, medio | Riesgos | ¿Algún activo crítico se ha quedado sin riesgo? |
| Control | A.7.5, protección contra agua y otros peligros. Se incluye por EJ-R2 | SoA | ¿El control apunta a un riesgo o a una obligación? |
| Medida | Cambiar el armario de sitio. Responsable: secretaría. Tratamiento: evitar | Riesgos y Plan | ¿Tiene responsable, coste y plazo? |
| Prueba | Foto con fecha y apunte en el acta de octubre | Hilo | ¿Tiene fecha, autor y sirve para ese control? |
| Revisión | La dirección ve que el riesgo ha bajado a 2 (1 × 2) y lo cierra | Riesgos y acta | ¿Lo encontrado ha cambiado algún riesgo, control u objetivo? |

## Una segunda cadena, todavía abierta

| Eslabón | Contenido |
|---|---|
| Asunto | Los portátiles salen del centro en las excursiones |
| Activo | EJ-02, portátiles de aula. Disponibilidad 3 de 5 |
| Riesgo | EJ-R1, un portátil se pierde porque se guardan en una mochila sin etiqueta. 3 × 2 = 6, medio |
| Controles | A.7.9 (equipos que salen de la oficina) y A.8.1 (equipos de los usuarios) |
| Medida | Etiqueta, cifrado del disco y hoja de préstamo. Riesgo previsto: 2 × 1 = 2, bajo |
| Prueba | Falta |

La pestaña Hilo marca esta cadena como incompleta y dice que el primer eslabón que falta es la prueba. Hasta que exista un registro con fecha, el control no se puede dar por cumplido: se queda como «parcial» en la declaración de aplicabilidad y la tarea sigue abierta en el plan.

## Por qué importa

- Si se escribe la política antes de mirar los riesgos, luego no hay forma de explicar por qué se eligió cada control.
- Si un control está en la declaración sin ningún riesgo ni obligación detrás, sobra o falta un riesgo.
- Si una medida no tiene prueba, para un auditor no existe.

[← Volver al README](../README.md)
