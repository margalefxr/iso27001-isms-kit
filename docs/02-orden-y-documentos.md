# Orden y documentos

Carpetas por cláusula, codificación de documentos y control documental.

[← Volver al README](../README.md) · [Cómo se trabaja](01-como-se-trabaja.md) · [Orden y documentos](02-orden-y-documentos.md) · [Plantillas del SGSI](03-plantillas-sgsi.md) · [Comprobar y mejorar](04-comprobar-y-mejorar.md) · [Contarlo y cerrarlo](05-contarlo-y-cerrarlo.md) · [Extras](06-extras.md)

---

## 6. Carpetas e índice de documentos

El número de carpeta coincide con la cláusula, así cualquiera encuentra las cosas sin preguntar.

| **Carpeta**      | **Qué guarda**                                                                           |
|------------------|------------------------------------------------------------------------------------------|
| 00 Gobierno      | Índice, plan de trabajo, actas, seguimiento                                              |
| 04 Contexto      | Contexto, partes interesadas, requisitos legales, alcance                                |
| 05 Liderazgo     | Política y funciones                                                                     |
| 06 Planificación | Método de riesgos, riesgos, plan de tratamiento, declaración de aplicabilidad, objetivos |
| 07 Soporte       | Competencias, concienciación, comunicación, control documental, salida de personas       |
| 08 Operación     | Inventario, operación, proveedores, copias, continuidad, incidentes, protección de datos |
| 09 Evaluación    | Indicadores, auditoría interna, revisión por la dirección                                |
| 10 Mejora        | No conformidades y acciones correctivas                                                  |
| 11 Dirección     | Informe para la dirección y decisiones                                                   |
| 12 Referencias   | Material de consulta y versiones retiradas                                               |

Cabecera que lleva todo documento:

| **Campo**            | **Contenido**                                           |
|----------------------|---------------------------------------------------------|
| Código y título      |                                                         |
| Versión y fecha      | v0.1, \[fecha\]                                         |
| Estado               | Borrador, pendiente de revisión y firma                 |
| Lo prepara           |                                                         |
| Lo aprueba           |                                                         |
| Requisitos que cubre | \[cláusula o control\]                                  |
| Control de versiones | Fecha, versión y qué ha cambiado, una línea por versión |

## 7. Mapa de documentos y codificación

Código: tipo y número, sin la versión. El número no cambia aunque cambie el título. La versión va dentro del documento y en el índice, nunca en el nombre del fichero que se enlaza.

| **Tipo** | **Para qué**                            | **Ejemplo**                      |
|----------|-----------------------------------------|----------------------------------|
| POL      | Reglas que firma la dirección           | POL-02 Política de seguridad     |
| MET      | Cómo se hace un análisis                | MET-01 Método de riesgos         |
| PRO      | Pasos de una tarea                      | PRO-05 Altas y bajas             |
| PLA      | Lo que se va a hacer, con fechas        | PLA-02 Plan de tratamiento       |
| REG      | Datos que se van rellenando             | REG-06 Inventario                |
| INF      | Lo que se cuenta a alguien en una fecha | INF-03 Informe para la dirección |
| ACT      | Reuniones y decisiones                  | ACT-03 Reunión de seguimiento    |

Apartados mínimos de cada documento. La cabecera es siempre la misma. «Oblig.» quiere decir que la norma pide tener esa información por escrito; lo demás ayuda, pero se puede unir o quitar.

| **Documento**                 | **Requisito**          | **Oblig.** | **Apartados**                                                             |
|-------------------------------|------------------------|------------|---------------------------------------------------------------------------|
| Alcance                       | 4.3                    | Sí         | Servicios, sedes, sistemas, dependencias, exclusiones con motivo          |
| Contexto y partes interesadas | 4.1, 4.2               | No         | Asuntos, partes, qué piden, qué se atiende                                |
| Política de seguridad         | 5.2                    | Sí         | Propósito, compromisos, reglas, firma, comunicación                       |
| Funciones                     | 5.3                    | No         | Tabla RACI, nombramientos, suplencias                                     |
| Método y registro de riesgos  | 6.1.2, 8.2             | Sí         | Escalas, criterio de aceptación, escenarios, dueños, resultados con fecha |
| Declaración de aplicabilidad  | 6.1.3                  | Sí         | Los 93 controles, motivo, estado, cómo se cumple                          |
| Plan de tratamiento           | 6.1.3, 8.3             | Sí         | Riesgo, medida, responsable, coste, plazo, aprobación, resultado          |
| Objetivos                     | 6.2                    | Sí         | Meta, medida, plazo, medios, responsable                                  |
| Competencias                  | 7.2                    | Sí         | Función, qué necesita, prueba, carencia                                   |
| Comunicación                  | 7.4                    | No         | Qué, cuándo, a quién, canal                                               |
| Control de documentos         | 7.5                    | No         | Códigos, versiones, aprobación, acceso, conservación                      |
| Operación                     | 8.1                    | Sí         | Procesos, criterios, cambios, proveedores, registros                      |
| Indicadores                   | 9.1                    | Sí         | Cálculo, meta, quién mide y quién analiza, resultado                      |
| Auditoría interna             | 9.2                    | Sí         | Programa, plan, muestra, hallazgos, informe                               |
| Revisión por la dirección     | 9.3                    | Sí         | Entradas, decisiones, recursos                                            |
| No conformidades              | 10.2                   | Sí         | Hecho, causa, acción, comprobación                                        |
| Inventario                    | A.5.9                  | Si aplica  | Activo, dueño, valoración, sitio, revisión                                |
| Uso aceptable                 | A.5.10                 | Si aplica  | Qué se puede hacer, qué no, a quién preguntar                             |
| Acceso                        | A.5.15                 | Si aplica  | Alta, permisos, revisión, baja, cuentas de administrador                  |
| Incidentes                    | A.5.24 a A.5.28        | Si aplica  | Canal, gravedad, respuesta, avisos, pruebas, lecciones                    |
| Continuidad y copias          | A.5.29, A.5.30, A.8.13 | Si aplica  | Servicios, tiempos, orden, contactos, pruebas                             |
| Requisitos legales            | A.5.31                 | Si aplica  | Norma o contrato, qué obliga, responsable, revisión                       |
| Datos personales              | A.5.34                 | Si aplica  | Tratamientos, encargados, derechos, plazos                                |

## 8. Control de documentos (cl. 7.5)

> 1\. Lo redacta quien conoce el tema y lo revisa otra persona.
>
> 2\. Lo aprueba la dirección o la persona en quien delegue.
>
> 3\. Se publica en su carpeta y se actualiza el índice.
>
> 4\. La versión anterior pasa a retirados, no se borra.
>
> 5\. Se revisa una vez al año o cuando cambie algo que lo afecte.

| **Cambio**                           | **Versión**   |
|--------------------------------------|---------------|
| Trabajo en borrador                  | 0.1, 0.2, 0.3 |
| Primera aprobación                   | 1.0           |
| Correcciones que no cambian el fondo | 1.1, 1.2      |
| Cambios de fondo                     | 2.0           |

Plazos de conservación: \[registro\] se guarda \[tiempo\] por \[ley, contrato o motivo\] y después \[se borra o se archiva\].

---

[← Volver al README](../README.md)
