# Auditoría Web — Informe técnico

**Engagement:** evolve-practice-2  
**Activo evaluado:** `https://web.academyx.es`  
**Fecha de verificación:** 19/12/2026  
**Ventana autorizada:** 19/12/2026–26/12/2026  
**Versión:** 1.0  
**Clasificación:** Evidencia de práctica — distribución controlada

> Informe elaborado a partir de las evidencias del vault. No se incluyen valores
> de cookies, credenciales ni secretos. Las evidencias HTTP originales pueden
> contener valores de cookies de sesión; sanitizarlas antes de compartirlas.

## Índice

1. [Datos del informe](#1-datos-del-informe)
2. [Control de cambios](#2-control-de-cambios)
3. [Introducción](#3-introducción)
4. [Resumen ejecutivo](#4-resumen-ejecutivo)
5. [Vulnerabilidades](#5-vulnerabilidades)

## 1. Datos del informe

| Campo                 | Valor                                                                                  |
| --------------------- | -------------------------------------------------------------------------------------- |
| Engagement            | evolve-practice-2                                                                      |
| Activo principal      | `https://web.academyx.es`                                                              |
| Alcance confirmado    | `web.academyx.es` y `*.web.academyx.es`                                                |
| Fecha de verificación | 19/12/2026                                                                             |
| Tipo de evaluación    | Evaluación técnica web autorizada, de práctica                                         |
| Fuentes               | Evidencias del vault y revalidaciones independientes incluidas en `findings/evidence/` |

## 2. Control de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 19/12/2026 | Primera versión del informe basada en las evidencias disponibles. |

## 3. Introducción

Este informe recoge los hallazgos confirmados durante la evaluación del sitio
web dentro del alcance autorizado. Se documentan el impacto sustentado por las
pruebas, la evidencia y las medidas recomendadas. Las hipótesis que no se
confirmaron y las pruebas bloqueadas se distinguen expresamente de las
vulnerabilidades.

### 3.1 Objetivo y alcance

Evaluar configuraciones y controles de seguridad observables en
`https://web.academyx.es`. El alcance autorizado incluye el dominio principal
y sus subdominios. Las pruebas se mantuvieron acotadas y no destructivas.

### 3.2 Exclusiones y limitaciones

- Las rutas que requieren una cuenta autenticada no pudieron evaluarse en
  profundidad porque el registro requiere un código de acceso no disponible.
- No se confirmó explotación de interceptación de tráfico ni acceso a datos
  mediante ataques de intermediario.
- Los resultados describen las respuestas y nodos examinados en la fecha
  indicada; la configuración puede cambiar.

### 3.3 Método de evaluación

Se contrastaron los hallazgos con evidencias originales y revalidaciones
independientes. Para las observaciones negativas se consideraron controles
comparables cuando estaban disponibles. La criticidad se presenta según el
CVSS 3.1 indicado en las notas de hallazgo; la puntuación no implica que se
haya demostrado la explotación del impacto potencial.

### 3.4 Documentación relacionada

- [Resultados por objetivo](../findings/objective-results.md)
- [Observaciones y resultados negativos](../findings/info_observations-and-negative-results.md)
- [Hallazgo: certificado TLS](../findings/low_01_expired-tls-certificate.md)
- [Hallazgo: cabeceras HTTP](../findings/low_02_missing-security-headers.md)

## 4. Resumen ejecutivo

### 4.1 Estado general

Se confirmaron **dos hallazgos de configuración**: un certificado TLS expirado
en uno de los dos backends resueltos para el dominio y la ausencia de varias
cabeceras HTTP de seguridad en las respuestas examinadas. El certificado
vigente en el otro backend y las cabeceras defensivas que sí están presentes
se reflejan para delimitar el alcance real de cada observación.

No se asigna una nota global: las evidencias disponibles no justifican una
calificación global de la seguridad del servicio.

### 4.2 Criticidad de los hallazgos confirmados

| Criticidad CVSS 3.1 | Cantidad |
|---|---:|
| Crítica | 0 |
| Alta | 0 |
| Media | 1 |
| Baja | 1 |
| **Total** | **2** |

### 4.3 Análisis CIA

El impacto indicado es potencial y condicionado a las circunstancias descritas
en cada hallazgo; no se demostró interceptación ni modificación de tráfico.

| Hallazgo | Confidencialidad | Integridad | Disponibilidad |
|---|---|---|---|
| Certificado expirado en un backend | Potencial, si un usuario omite avisos y existe un intermediario en la ruta | Potencial, bajo las mismas condiciones | No observado |
| Cabeceras de seguridad ausentes | Potencialmente afectada según el vector y el contexto del navegador | Potencialmente afectada según el vector y el contexto del navegador | No observado |

### 4.4 Resumen de vulnerabilidades

1. **Certificado TLS expirado en uno de los backends** — Media, CVSS 3.1: 4.2.
   La dirección `91.99.71.6` presentó un certificado expirado; la dirección
   `88.198.125.129` presentó un certificado vigente.
2. **Cabeceras HTTP de seguridad ausentes** — Baja, CVSS 3.1: 3.1. HSTS, CSP,
   Referrer-Policy y Permissions-Policy no aparecieron en las respuestas
   revisadas de ambos backends. `X-Frame-Options: SAMEORIGIN` y
   `X-Content-Type-Options: nosniff` sí estaban presentes.

### 4.5 Conclusión

La prioridad inmediata es corregir la divergencia del certificado entre
backends y asegurar que la renovación se aplique de forma uniforme. A
continuación, conviene establecer una política de cabeceras apropiada para la
aplicación. Las pruebas disponibles no sustentan las hipótesis de SQL
Injection, XSS reflejado, credenciales por defecto ni exposición de archivos
de entorno; varias pruebas autenticadas quedaron bloqueadas y no deben
interpretarse como resultados negativos.

## 5. Vulnerabilidades

### 5.1 Hallazgos confirmados

#### 5.1.1 Certificado TLS expirado en uno de los backends

##### Evaluación

| Campo | Resultado |
|---|---|
| Criticidad | Media |
| CVSS 3.1 | 4.2 — `AV:N/AC:H/PR:N/UI:R/S:U/C:L/I:L/A:N` |
| Activo | `https://web.academyx.es:443` |
| Estado | Confirmado en `91.99.71.6`; no presente en `88.198.125.129` |
| Referencia interna | [LOW-01](../findings/low_01_expired-tls-certificate.md) |

##### Descripción

La revalidación del 19/12/2026 encontró que el backend `91.99.71.6` sirve un
certificado cuyo `notAfter` es **05/12/2026 10:55:05 GMT**. Un cliente TLS con
validación normal rechazó la conexión con el error de certificado expirado.
El segundo backend, `88.198.125.129`, sirvió un certificado vigente con fecha
de expiración **03/02/2027**. Ambos backends se asociaron al mismo nombre de
host, por lo que las conexiones dirigidas al nodo con el certificado expirado
pueden fallar la validación TLS.

La revalidación aisló cada backend y confirmó que el servicio respondía al
desactivar la validación TLS; esto descarta una caída del servicio como causa
del error, pero no demuestra un ataque de intermediario. El riesgo de
interceptación requiere condiciones adicionales, incluida la presencia de un
intermediario y que el usuario ignore una advertencia de seguridad.

##### Evidencias

1. [Revalidación TLS independiente](../findings/evidence/low_01_fresh_repro_2026-12-19.txt):
   identifica los dos certificados, las fechas de expiración y el fallo de
   validación aislado al backend `91.99.71.6`.
2. [Captura original del certificado](../exploit/tls_cert.txt): coincide con
   el certificado expirado observado en la revalidación.

##### Recomendaciones

- Instalar y verificar un certificado vigente en todos los backends que puedan
  atender el dominio.
- Comprobar la cadena de certificados y la validación del nombre del host en
  cada nodo después de cualquier renovación.
- Automatizar la renovación y añadir alertas previas a la expiración.

##### Referencias

- [OWASP — Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [Let’s Encrypt — Renewal](https://letsencrypt.org/docs/renewal/)

#### 5.1.2 Cabeceras HTTP de seguridad ausentes

##### Evaluación

| Campo | Resultado |
|---|---|
| Criticidad | Baja |
| CVSS 3.1 | 3.1 — `AV:N/AC:H/PR:N/UI:R/S:U/C:N/I:L/A:N` |
| Activo | `https://web.academyx.es/` |
| Estado | Confirmado en las respuestas revisadas de ambos backends |
| Referencia interna | [LOW-02](../findings/low_02_missing-security-headers.md) |

##### Descripción

Las respuestas examinadas no incluyeron las cabeceras
`Strict-Transport-Security`, `Content-Security-Policy`, `Referrer-Policy` ni
`Permissions-Policy`. La revalidación directa de ambos backends produjo el
mismo resultado. Sí se observaron `X-Frame-Options: SAMEORIGIN` y
`X-Content-Type-Options: nosniff`; por tanto, no se atribuye a esta evidencia
una ausencia de protección anti-iframe.

La falta de estas cabeceras reduce medidas de defensa en profundidad del
navegador. No se demostró por sí sola una vulnerabilidad de inyección ni una
filtración de datos; el impacto depende de los vectores y del uso de la
aplicación.

##### Evidencias

1. [Revisión por backend](../findings/evidence/low02_fresh_per_ip.txt):
   las cuatro cabeceras están ausentes en `88.198.125.129` y `91.99.71.6`;
   las cabeceras `X-Frame-Options` y `X-Content-Type-Options` están presentes.
2. [Hallazgo original](../findings/low_02_missing-security-headers.md):
   registra la observación inicial y la revalidación.

##### Recomendaciones

- Habilitar HSTS tras confirmar que todos los subdominios previstos soportan
  HTTPS y que la configuración es compatible con el servicio.
- Definir una CSP ajustada a los recursos legítimos de la aplicación.
- Configurar `Referrer-Policy` con una política restrictiva, por ejemplo
  `strict-origin-when-cross-origin`.
- Definir `Permissions-Policy` para limitar las funciones del navegador que
  la aplicación no necesita.
- Verificar las cabeceras en las respuestas pertinentes de todos los nodos y
  rutas relevantes tras el despliegue.

##### Referencias

- [OWASP — HTTP Security Response Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html)
- [MDN — Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security)
- [MDN — Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy)

### 5.2 Otras pruebas y resultados

Estos resultados no son hallazgos confirmados. “No confirmado” se limita a las
pruebas realizadas; “bloqueado” indica que no se pudo completar la prueba.

| Área | Resultado documentado |
|---|---|
| SQL Injection en búsqueda | No confirmada; las pruebas y el análisis registrado no encontraron indicios de inyección. |
| XSS reflejado en búsqueda | No confirmado; los caracteres especiales observados se escaparon en los contextos revisados. |
| Enumeración de usuarios en login | No confirmada; las respuestas y tiempos observados no mostraron diferencias relevantes. |
| Limitación de intentos de login | Control presente; se observaron respuestas `429` tras varios intentos fallidos. |
| Credenciales por defecto | No confirmadas en las combinaciones acotadas revisadas. |
| Acceso a `/.env` y `/.git` | No confirmado; las variantes probadas devolvieron `403` o errores de solicitud. |
| Errores detallados de producción | No confirmados en los casos revisados; no se observaron trazas ni rutas internas. |
| IDOR autenticado y controles de subida | Bloqueados/no evaluados completamente por requerir una cuenta autenticada. |
| IDOR en catálogo público | No aplicable a los recursos revisados: contienen datos de catálogo públicos y no se identificó un límite de autorización. |

Para el detalle de alcance y resultados, consultar [Resultados por objetivo](../findings/objective-results.md)
y [Observaciones y resultados negativos](../findings/info_observations-and-negative-results.md).
