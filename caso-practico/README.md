# Caso práctico: el SGSI de una academia de idiomas

[← Volver al README](../README.md)

Un SGSI completo para una organización pequeña, con el motivo de cada decisión. La academia es inventada y los números también. He intentado que se vea por qué se trata cada riesgo, qué descarté, cuánto cuesta y qué controles dejo fuera.

## 1. La organización

| Dato | Valor |
|---|---|
| Quién | «Empresa Ejemplo, S.L.», academia de idiomas con una sola sede |
| Tamaño | 25 personas: dirección, 3 en secretaría, 1 coordinador y 20 profesores, la mitad a media jornada |
| Alumnos | Unos 600 al año, el 40 % menores de edad |
| Sistemas | Aplicación de matrículas y cobros contratada en la nube, correo y ofimática en la nube, 3 portátiles en secretaría, 12 portátiles de aula y una Wi-Fi |
| Informática | Un técnico externo, 4 horas al mes |
| Por qué ahora | Una empresa que manda a su plantilla a clases pide por contrato garantías de seguridad y protección de datos. La academia quiere poder enseñar un SGSI ordenado; la certificación se decidirá más adelante |

**Supuestos.** No hay desarrollo de software propio. Los pagos con tarjeta los procesa la pasarela de la aplicación de matrículas: la academia no guarda números de tarjeta. El presupuesto para el primer año es pequeño y la dirección quiere saber el coste de cada medida.

## 2. Alcance

**Dentro:** matrícula, clases y evaluación en la sede, incluida la aplicación de matrículas contratada y las cuentas de correo del personal.

**Fuera:** la cafetería del edificio, que es de otra empresa y tiene su propia red. Se excluye porque la academia no la gestiona ni pasa información por ella. Si un día compartieran red, habría que revisar el alcance.

## 3. Activos

La importancia es la nota más alta de las cinco dimensiones de MAGERIT v3 (confidencialidad, integridad, trazabilidad, autenticidad y disponibilidad).

| ID | Activo | Lo que más pesa | Importancia |
|---|---|---|---|
| A01 | Aplicación de matrículas y cobros | Disponibilidad en septiembre y confidencialidad de datos de alumnos y pagos | 4 |
| A02 | Cuentas de correo y ofimática del personal | Autenticidad: desde ellas se escribe a las familias | 4 |
| A03 | Exámenes corregidos en papel | Integridad: son la prueba de la nota | 4 |
| A04 | Portátiles de aula (12) | Disponibilidad | 3 |
| A05 | Portátiles de secretaría (3) | Confidencialidad: tienen sesión abierta en la aplicación y el correo | 4 |
| A06 | Wi-Fi | Hoy es una sola red para alumnos y personal | 3 |
| A07 | Fichas de salud y alergias de alumnos menores, en papel | Confidencialidad: datos de salud de menores | 5 |
| A08 | Conocimiento de cómo se hacen las matrículas | Disponibilidad: lo sabe una sola persona | 4 |

## 4. Riesgos

Escala de 1 a 5 para probabilidad e impacto. Riesgo = probabilidad × impacto. Niveles: 1 a 4 bajo, 5 a 9 medio, 10 a 14 alto, 15 a 25 crítico. Se puntúa con lo que hay hoy.

| ID | Qué puede pasar y por qué | Activo | P × I | Nivel | Decisión |
|---|---|---|---|---|---|
| R01 | Un correo falso roba la contraseña de secretaría y desde esa cuenta se pide a las familias que paguen en otra cuenta bancaria. No hay segundo factor | A02 | 4 × 4 = 16 | Crítico | Reducir |
| R02 | Las fichas de salud se ven desde el mostrador porque el archivador está abierto en recepción | A07 | 3 × 5 = 15 | Crítico | Reducir |
| R03 | Un alumno conectado a la Wi-Fi llega a los portátiles de secretaría, porque comparten red | A05, A06 | 3 × 4 = 12 | Alto | Reducir |
| R04 | La persona que lleva las matrículas está de baja en septiembre y nadie más sabe hacerlas | A08 | 3 × 4 = 12 | Alto | Reducir |
| R05 | Fuga de datos en el proveedor de la aplicación de matrículas | A01 | 2 × 5 = 10 | Alto | Reducir y aceptar el resto |
| R06 | La aplicación se cae en la semana de matrícula | A01 | 2 × 4 = 8 | Medio | Reducir |
| R07 | Una gotera estropea los exámenes, porque el armario está bajo una tubería | A03 | 2 × 4 = 8 | Medio | Evitar |
| R08 | Se pierde un portátil de aula en una excursión; van en una mochila sin etiqueta | A04 | 3 × 2 = 6 | Medio | Reducir |
| R09 | Un programa malicioso cifra los documentos guardados en un portátil de secretaría | A05 | 2 × 3 = 6 | Medio | Aceptar |
| R10 | Roban portátiles de noche | A04, A05 | 1 × 3 = 3 | Bajo | Aceptar |

## 5. Tratamiento: qué se hace, qué se descarta y por qué

| Riesgo | Medida elegida | Coste | Alternativa descartada y motivo | Residual previsto |
|---|---|---|---|---|
| R01 | Segundo factor obligatorio en todas las cuentas y una charla de 30 minutos sobre correos falsos. Cambios de cuenta bancaria solo confirmados por teléfono | 0 € (viene en la licencia) y 6 h internas | Filtro de correo avanzado de pago, unos 900 € al año. Se deja para revisar en 12 meses: el segundo factor ataca la causa principal, que es la contraseña robada | 2 × 4 = 8, medio |
| R02 | Archivador con llave dentro de secretaría y lista de quién tiene llave | 80 € | Digitalizar las fichas en la aplicación de matrículas. Descartado: mueve datos de salud de menores a un tercero, obliga a revisar el contrato y no baja el riesgo de forma clara | 1 × 5 = 5, medio |
| R03 | Red de invitados separada para alumnos; la del personal, con otra clave | 120 € (2 h del técnico); el router ya lo permite | Comprar un equipo de red nuevo. No hace falta: el actual separa redes | 1 × 4 = 4, bajo |
| R04 | Procedimiento de matrícula por escrito y una segunda persona formada antes de julio | 8 h internas | Contratar refuerzo en septiembre. Más caro y no resuelve que el conocimiento esté en una sola cabeza | 3 × 3 = 9, medio. La baja puede pasar igual; lo que baja es el daño |
| R05 | Contrato de encargado de tratamiento con aviso de incidentes en 48 h, copia propia semanal de los datos y revisión anual de la certificación del proveedor | 2 h internas al año | Cambiar de proveedor. No baja el riesgo: cualquier proveedor puede sufrir una fuga, y la migración cuesta | 2 × 5 = 10, alto. **La dirección lo acepta por escrito** hasta la revisión anual |
| R06 | Exportación semanal y matrícula en papel si la aplicación cae más de 4 horas | 1 h al mes | Un proveedor con más garantía de servicio. El actual no ha fallado en el último año; no compensa migrar | 2 × 3 = 6, medio |
| R07 | Cambiar el armario de sitio | 0 € | Pedir a la propiedad que arregle la tubería. Se pide igual, pero no depende de la academia | 1 × 2 = 2, bajo |
| R08 | Etiqueta, cifrado del disco y hoja de préstamo | 0 € | Prohibir llevar portátiles a excursiones. Afecta a las clases y la medida elegida es suficiente | 2 × 1 = 2, bajo |
| R09 | Se acepta. Ya hay antivirus y actualizaciones automáticas, y los documentos viven en la nube con historial de versiones | 0 € | Herramienta de protección de equipos de pago. No compensa para 3 portátiles con los datos en la nube | Sin cambio |
| R10 | Se acepta. La sede tiene alarma conectada a central | 0 € | Cámaras propias. Ver el control A.7.4 más abajo | Sin cambio |

**Coste del primer año:** 200 € y unas 20 horas internas, más 2 horas al año para revisar al proveedor.

**Por qué R05 se acepta en alto.** El contrato reparte responsabilidades, pero no hace menos probable que el proveedor sufra una fuga. Las medidas razonables están puestas y la siguiente opción, cambiar de proveedor, no lo arregla. La dirección lo sabe, lo acepta por escrito y se revisa cada año. Prefiero dejarlo en alto y firmado que bajarlo en la hoja por tener un contrato.

## 6. Declaración de aplicabilidad: extracto

Los 93 controles van en la [hoja](../plantillas/hoja_sgsi_iso27001.xlsx). Aquí van los que tienen más que explicar.

| Control | ¿Aplica? | Motivo |
|---|---|---|
| A.5.17 Información de autenticación y A.8.5 Autenticación segura | Sí | R01. Segundo factor en todas las cuentas |
| A.5.19 a A.5.23 Proveedores y servicios en la nube | Sí | R05 y R06. La aplicación de matrículas es el sistema más importante y no es nuestra |
| A.5.7 Inteligencia de amenazas | Sí, en versión ligera | Suscripción a los avisos gratuitos de INCIBE para empresas y repaso mensual. No hace falta más para este tamaño |
| A.5.34 Privacidad y datos personales | Sí | R02. Datos de salud de menores y registro de tratamientos |
| A.5.37 Procedimientos de operación documentados | Sí | R04. Matrícula por escrito |
| A.7.4 Vigilancia de los locales | Sí, con lo que ya hay | La alarma conectada a central cubre la vigilancia fuera de horario. No se ponen cámaras propias: el robo nocturno es bajo y está aceptado (R10), y grabar en un centro con menores añadiría obligaciones de protección de datos sin reducir un riesgo relevante |
| A.8.20 y A.8.22 Seguridad y separación de redes | Sí | R03 |
| A.8.4 Acceso al código fuente | **No** | No hay desarrollo propio |
| A.8.25, A.8.27, A.8.28, A.8.30 y A.8.31 Desarrollo seguro | **No** | No hay desarrollo propio ni se encarga a terceros. La seguridad de la aplicación contratada se exige por contrato (A.5.20) y se revisa como proveedor (A.5.22) |
| A.8.26 Requisitos de seguridad de las aplicaciones y A.8.29 Pruebas de aceptación | Sí, en versión ligera | Aunque no se programe, sí se contratan aplicaciones: antes de contratar o cambiar una se escriben los requisitos (segundo factor, exportación de datos, aviso de incidentes) y se comprueban antes de usarla |
| A.8.33 Información de pruebas | **No** | Mismo motivo: no hay entorno de desarrollo ni de pruebas |

Si mañana la academia hiciera su propia aplicación, A.8.4 y los controles de desarrollo pasarían a aplicar y habría que repetir el análisis de riesgos.

## 7. Decisiones para la dirección

| Decisión | Propuesta | Coste | Si no se hace |
|---|---|---|---|
| Segundo factor obligatorio desde el 1 de marzo | Sí, para todas las cuentas sin excepción | 0 € | R01 sigue en crítico: una sola contraseña robada basta para engañar a las familias |
| Separar la Wi-Fi de alumnos | Sí, en la próxima visita del técnico | 120 € | R03 sigue en alto |
| Aceptar el riesgo residual del proveedor (R05) | Aceptar por escrito y revisar cada año | 2 h al año | Quedaría un riesgo alto sin dueño ni firma, y un auditor lo señalaría |

## 8. Cómo se sabrá que funciona

| Objetivo | Indicador | Meta | Cada cuánto |
|---|---|---|---|
| Cuentas protegidas | Cuentas con segundo factor / cuentas activas | 100 % en marzo | Mensual |
| Personal preparado | Personas que han hecho la charla / plantilla | 100 % antes de septiembre | Trimestral |
| Matrícula sin depender de una persona | Personas que saben hacer una matrícula completa | 2 antes de julio | Una vez, y al cambiar personal |
| Datos recuperables | Prueba de recuperación de la copia semanal con resultado correcto | 2 al año | Semestral |

## 9. Límites del caso

- Es una organización pequeña y sencilla a propósito. Con 200 personas o con desarrollo propio, el alcance, los riesgos y la declaración de aplicabilidad serían otros.
- Los costes son orientativos y sirven para comparar alternativas, no como presupuesto.
- La fase que se describe es la documental: los residuales son previsiones hasta que las medidas funcionen y haya registros.
- No es asesoramiento legal. Lo que toca a protección de datos lo revisa un profesional.

Cada documento de este caso se puede montar con las [plantillas del kit](../docs/03-plantillas-sgsi.md), y la cadena de la gotera (R07 aquí, EJ-R2 en la hoja) está explicada paso a paso en el [ejemplo de cadena completa](../docs/ejemplo-cadena-completa.md).

[← Volver al README](../README.md)
