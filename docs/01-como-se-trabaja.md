# Cómo se trabaja

Antes de empezar, método por fases, trazabilidad de cada control, plan de ocho semanas y guía de estilo.

[← Volver al README](../README.md) · [Cómo se trabaja](01-como-se-trabaja.md) · [Orden y documentos](02-orden-y-documentos.md) · [Plantillas del SGSI](03-plantillas-sgsi.md) · [Comprobar y mejorar](04-comprobar-y-mejorar.md) · [Contarlo y cerrarlo](05-contarlo-y-cerrarlo.md) · [Extras](06-extras.md)

---

## 1. Antes de empezar

Esto conviene dejarlo escrito el primer día.

| **Campo**                                                       | **Contenido** |
|-----------------------------------------------------------------|---------------|
| Qué se va a entregar y qué no                                   |               |
| Quién decide y quién contesta dudas, con suplente               |               |
| Fechas de inicio, revisión y cierre                             |               |
| Sitio de trabajo y cuentas (de la organización, no personales)  |               |
| Acceso a sistemas: ninguno, lectura o cuál                      |               |
| Confidencialidad: documento firmado y copia para las dos partes |               |
| De quién es lo que se haga y qué método previo aporta cada uno  |               |
| Herramientas permitidas, incluidos los asistentes de IA         |               |
| Qué pasa con ficheros y accesos al acabar                       |               |

Primeras preguntas a la dirección:

- ¿Por qué ahora? ¿Lo pide un cliente, una ley o sale de dentro?

- ¿Qué servicio no puede fallar?

- ¿Qué ha ido mal en los dos últimos años?

- ¿Quién más tiene que estar de acuerdo?

- ¿Qué presupuesto y cuántas horas de la plantilla hay de verdad?

- ¿Qué sería un buen resultado para \[fecha\]?

## 2. Método

El orden importa: cada documento usa lo que sale del anterior. Si se empieza por las políticas sin haber mirado los riesgos, luego no hay forma de explicar por qué se eligió cada control.

| **Fase**                      | **Qué se hace**                                                                              | **Se termina cuando**                                                                 |
|-------------------------------|----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| 0\. Documentar y diagnosticar | Alcance, contexto, inventario, riesgos, declaración de aplicabilidad y lista de carencias    | La dirección ha leído y firmado los documentos de base y sabe qué decisiones le tocan |
| 1\. Poner en marcha           | Medidas del plan de tratamiento, formación y registros del día a día                         | Hay registros de varios meses que demuestran que los controles funcionan              |
| 2\. Comprobar y certificar    | Auditoría interna, revisión por la dirección, correcciones y auditoría externa en dos etapas | Las no conformidades mayores están cerradas                                           |

### Reglas de trabajo

> 1\. Un solo sitio para cada dato. El índice manda sobre las versiones y la hoja de seguimiento sobre tareas, riesgos y horas.
>
> 2\. Un documento sin firma es un borrador. No se marca como aprobado ni como vigente.
>
> 3\. No se inventan registros con fecha pasada. Si algo no se hizo, se apunta como carencia.
>
> 4\. Lo que no se puede confirmar se marca con \[VERIFICAR\] y se sigue con el resto.
>
> 5\. Quien documenta no cambia sistemas en producción. El arreglo técnico va al plan y lo hace quien lleva los sistemas.
>
> 6\. Las decisiones son de la dirección. Se le lleva una propuesta con coste, plazo y qué pasa si no se hace.

### Tres cosas que no hay que mezclar

| **Tipo**          | **Qué es**                                                                | **A dónde va**                               |
|-------------------|---------------------------------------------------------------------------|----------------------------------------------|
| No conformidad    | No se cumple un requisito de la norma, de la ley o de un documento propio | Registro de no conformidades (cl. 10)        |
| Fallo técnico     | Un punto débil en un sistema o en su configuración                        | Plan de tratamiento, con responsable técnico |
| Riesgo de negocio | Lo que podría pasar y cuánto daño haría                                   | Registro de riesgos                          |

## 3. De dónde sale cada control

Un auditor coge un control cualquiera y pide ver de dónde sale y qué prueba hay de que se hace. Cada paso de esta tabla usa lo que sale del anterior, y si falta uno el control queda sin justificar.

| **Paso**                          | **Qué sale**                                    | **Qué usa de lo anterior**                         | **Pregunta de control**                                                |
|-----------------------------------|-------------------------------------------------|----------------------------------------------------|------------------------------------------------------------------------|
| 1\. Contexto y partes interesadas | Asuntos y requisitos                            | Conversaciones con la dirección, contratos y leyes | ¿Hay algún asunto que no llegue a ningún riesgo, objetivo o requisito? |
| 2\. Alcance                       | Qué entra y qué no                              | Asuntos, requisitos y dependencias                 | ¿Está dentro todo lo que hace falta para dar el servicio?              |
| 3\. Activos                       | Lista con dueño e importancia                   | Alcance                                            | ¿Hay activos fuera del alcance o partes del alcance sin activos?       |
| 4\. Riesgos                       | Escenarios con nivel y dueño                    | Activos y asuntos                                  | ¿Algún activo crítico no tiene ningún riesgo?                          |
| 5\. Declaración de aplicabilidad  | 93 controles con motivo                         | Riesgos, leyes y contratos                         | ¿Cada control elegido apunta a un riesgo o a una obligación?           |
| 6\. Plan de tratamiento           | Medidas con responsable, coste y plazo          | Riesgos y controles                                | ¿Hay riesgos altos sin medida o medidas sin riesgo?                    |
| 7\. Pruebas                       | Registros de que se hace                        | Plan y controles                                   | ¿La prueba tiene fecha, autor y sirve para ese control?                |
| 8\. Evaluación y mejora           | Indicadores, auditoría, revisión y correcciones | Todo lo anterior                                   | ¿Lo que se encontró ha cambiado algún riesgo, control u objetivo?      |

Ejemplo de una cadena completa, inventada:

| **Paso**                     | **Contenido**                                                           |
|------------------------------|-------------------------------------------------------------------------|
| *Ejemplo ficticio: Contexto* | *Las familias pueden pedir ver los exámenes durante el curso.*          |
| *Ejemplo ficticio: Activo*   | *EJ-03, exámenes corregidos en papel. Dueño: profesorado.*              |
| *Ejemplo ficticio: Riesgo*   | *EJ-R2, una gotera estropea los exámenes. 2 × 4 = 8, medio.*            |
| *Ejemplo ficticio: Control*  | *A.7.5, protección contra agua y otros peligros. Se incluye por EJ-R2.* |
| *Ejemplo ficticio: Medida*   | *Cambiar el armario de sitio. Responsable: secretaría.*                 |
| *Ejemplo ficticio: Prueba*   | *Foto con fecha y apunte en el acta de octubre.*                        |
| *Ejemplo ficticio: Revisión* | *La dirección ve que el riesgo ha bajado a 2 y lo cierra.*              |

La pestaña Hilo de la hoja lleva una línea por cadena y avisa de los huecos.

## 4. Plan de trabajo por semanas

Para la fase documental de una organización pequeña con una persona a media jornada y alguien de dentro que conteste. Son ocho semanas orientativas: si la dirección o el responsable técnico tardan en contestar, se alarga.

| **Semana** | **Trabajo**                                                                                         | **Quién lo mueve**             | **Qué queda al acabar**                    |
|------------|-----------------------------------------------------------------------------------------------------|--------------------------------|--------------------------------------------|
| 1          | Reunión de inicio, permisos y confidencialidad firmados, lectura de lo que ya hay, índice y tablero | Coordinación                   | Encargo por escrito y lista de documentos  |
| 2          | Contexto, partes interesadas, requisitos legales y alcance                                          | Coordinación y dirección       | Alcance leído por la dirección             |
| 3          | Inventario y valoración de activos                                                                  | Responsable técnico y dueños   | Lista revisada por quien la usa            |
| 4          | Método, escenarios y puntuación, en una sesión con los dueños                                       | Coordinación                   | Riesgos puntuados                          |
| 5          | Declaración de aplicabilidad y plan de tratamiento                                                  | Coordinación y técnico         | Cada riesgo alto con medida, coste y plazo |
| 6          | Política, funciones, procedimientos y registros vacíos listos para usar                             | Coordinación                   | Documentos en borrador completos           |
| 7          | Revisión cruzada: otra persona sigue el hilo de cinco controles                                     | Alguien que no lo haya escrito | Lista de fallos corregida                  |
| 8          | Informe, sesión de firma y entrega                                                                  | Dirección y coordinación       | Firmas, decisiones con fecha y recibí      |

Después vienen los meses de registros, la auditoría interna, la revisión por la dirección y la auditoría externa. No hay un mínimo de meses en la norma: el auditor tiene que ver que el sistema funciona, y la entidad de certificación dice qué espera.

### Quién hace qué en el equipo

| **Papel**      | **Se encarga de**                                           | **No le toca**           |
|----------------|-------------------------------------------------------------|--------------------------|
| Coordinación   | Plan, índice, reuniones, coherencia, trato con la dirección | Decidir por la dirección |
| Análisis       | Contexto, activos, riesgos y declaración de aplicabilidad   | Cambiar sistemas         |
| Enlace técnico | Contestar preguntas y decir cuánto cuesta cada medida       | Redactar políticas       |
| Revisión       | Leer lo que han escrito otros y seguir el hilo              | Revisar lo propio        |
| Dirección      | Decidir, firmar y poner medios                              | Redactar                 |

### Rutina de cada semana

> 1\. Lunes: mirar plazos y elegir como mucho tres entregas.
>
> 2\. Reunión corta: qué está hecho, qué se atasca y quién lo desbloquea.
>
> 3\. Cada tarea tiene una persona, una fecha y algo que se puede enseñar.
>
> 4\. Lo que depende de otros se pide por escrito, con fecha y con lo que pasará si no llega.
>
> 5\. Viernes: actualizar índice, versiones y horas, y escribir tres líneas para la dirección.

Una tarea está hecha cuando el documento está en su carpeta, el índice al día, alguien lo ha revisado y no quedan marcas sin explicar.

## 5. Guía de estilo

| **En lugar de**                         | **Mejor**                                                                       |
|-----------------------------------------|---------------------------------------------------------------------------------|
| Se procederá a la realización de copias | Se hace una copia cada noche                                                    |
| Se recomienda valorar la posibilidad de | Proponemos \[medida\] antes de \[fecha\]                                        |
| Gestión robusta e integral de accesos   | Cada persona entra con su cuenta y \[cargo\] revisa los permisos cada trimestre |
| El control está cumplido                | Se cumple. Prueba: \[registro\] del \[fecha\]                                   |
| Próximamente                            | \[fecha\], o «sin fecha»                                                        |

- Una idea por frase y el dato delante.

- El mismo nombre para la misma cosa en todos los documentos.

- Las políticas dicen lo que hay que hacer; el estado y los problemas van en los registros.

- Siglas explicadas la primera vez.

- Fechas completas. Nada de «la semana pasada».

- Un dato vive en un documento y los demás lo citan por su código.

- Tablas para comparar o rellenar; para explicar, frases.

- Leerlo en voz alta antes de darlo por bueno.

| **Marca**           | **Cuándo se usa**                               | **Quién la quita**                |
|---------------------|-------------------------------------------------|-----------------------------------|
| \[PENDIENTE: dato\] | Falta un dato y se sabe cuál                    | Quien lo consigue                 |
| \[VERIFICAR\]       | Hay un dato, pero no está comprobado            | Quien lo comprueba, con la fuente |
| \[DECIDE: cargo\]   | Toca elegir y no le corresponde a quien escribe | Quien decide, en acta             |

---

[← Volver al README](../README.md)
