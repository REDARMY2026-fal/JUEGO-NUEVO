# Reconstrucción Nacional — auditoría inicial de seguridad

**Fecha de revisión:** 6 de diciembre de 2026  
**Repositorio:** `REDARMY2026-fal/JUEGO-NUEVO`  
**Base examinada:** rama `main`, aplicación estática `index.html`  
**Rama de correcciones:** `audit/security-review-2026-12-06`  
**Alcance:** revisión estática del código y pruebas aisladas de los normalizadores. No es una prueba de penetración ni una certificación.

## Arquitectura observada

- La aplicación es una página estática con interfaz en `index.html` y lógica en `app.js`.
- El repositorio no contiene un manifiesto de paquetes ni dependencias de JavaScript instaladas por el proyecto.
- El estado de juego se guarda localmente en `localStorage` con la clave `rn_save_v1`; existe un respaldo local `rn_previous_save_v1`.
- La lógica del juego está separada en `app.js`; no contiene llamadas `fetch`, `XMLHttpRequest`, `eval` ni `new Function`.
- No se observan endpoints de servidor ni autenticación conectada al juego en esta versión.
- Por tanto, las partidas son locales al navegador. No existe todavía sincronización en la nube ni una autoridad de servidor que valide el estado.

## Hallazgos y estado

### H-01 — El estado de partida es modificable desde el cliente
**Riesgo:** alto si en el futuro se utiliza para resultados competitivos, rankings o datos compartidos; esperado para un simulador local individual.

El usuario puede inspeccionar y modificar su propio `localStorage`. Los valores del cliente no deben tratarse como datos confiables en un backend futuro.

**Medida requerida para la nube:** cada partida debe tener propietario verificado en servidor; validar permisos y transiciones de estado del lado servidor; nunca confiar en dinero, votos, resultados o permisos enviados por el navegador.

**Estado:** pendiente de arquitectura cloud; no se presenta como vulnerabilidad remota actual.

### H-02 — Validación parcial de partidas guardadas
**Riesgo:** medio.

La función original `readSave()` analizaba JSON y normalizaba algunos campos, pero hacía una combinación superficial con valores predeterminados y dejaba estructuras anidadas sin validación suficiente.

**Correcciones en la rama de auditoría:**
- Rechazar guardados de más de 1 MB.
- Eliminar claves peligrosas de prototipo y métodos heredados al copiar objetos guardados.
- Si falla cualquier paso de validación, restablecer el estado en memoria a los valores predeterminados en vez de dejar una carga parcial.
- Limitar profundidad, cantidad de claves y tamaño de arreglos.
- Normalizar candidatos, distritos, conteos, votos y porcentajes electorales.
- Limitar colecciones de gabinete, coalición, créditos, empresas e historial.
- Preservar los campos económicos necesarios para el cálculo de amortizaciones y rentabilidad de empresas, normalizando sus valores.
- Normalizar el balance externo y los datos macroeconómicos históricos antes de mostrarlos o reutilizarlos.
- Normalizar campos textuales y numéricos que se imprimen en la interfaz.

**Estado:** corrección implementada en rama aislada; falta prueba funcional completa en navegador.

### H-03 — Inserción HTML de un campo de coalición
**Riesgo:** medio para partidas manipuladas/importadas; bajo en la partida local normal.

El bloque político (`p.bloc`) se insertaba en `innerHTML` sin escape. Se corrigió usando `escapeHTML` y una lista permitida de valores de bloque (`Oficialismo`, `Aliado`, `Independiente`, `Oposición`).

**Estado:** corregido en la rama de auditoría.

### H-04 — Datos electorales dentro de atributos de estilo
**Riesgo:** medio para partidas manipuladas.

Los porcentajes de escrutinio se utilizan para construir atributos de ancho CSS. Si se acepta una cadena arbitraria en vez de un número, el HTML generado puede quedar malformado y abrir una vía de inyección.

**Correcciones en la rama de auditoría:**
- Normalizar `counted` y porcentajes a valores numéricos acotados.
- Normalizar votos, totales, años, distritos y rondas electorales.
- Limitar la cantidad de candidatos y distritos.

**Estado:** corrección implementada; requiere verificación visual y funcional.

### H-05 — Uso de `innerHTML`
**Riesgo:** superficie de mantenimiento.

Se identificaron 42 asignaciones a `innerHTML`. Muchas utilizan textos constantes, datos de catálogos internos o campos ya escapados. Se corrigieron los campos de estado que podían interpolarse sin escape y se añadieron normalizadores. Aun así, cada nueva característica debe revisar el origen y el contexto de cada dato dinámico.

**Recomendación:** preferir `textContent` y creación de nodos DOM para datos variables. El escape HTML no sustituye validaciones contextuales para CSS, URLs o atributos.

### H-06 — Cabeceras HTTP y política CSP
**Riesgo:** configurado en el preview de Vercel; dominio de producción/GitHub Pages pendiente de verificación.

Se movió el bloque JavaScript inline a `app.js` para permitir una política que no autoriza scripts inline. Se añadió una CSP mediante meta etiqueta para el alojamiento estático y `vercel.json` para aplicar cabeceras HTTP en Vercel.

**Cabeceras observadas en el preview:** HSTS, CSP con `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy` y `Permissions-Policy`.

La CSP mantiene `style-src 'unsafe-inline'` porque la interfaz usa numerosos atributos `style` y un bloque de CSS inline. No se habilitó `unsafe-inline` para scripts. La meta CSP no puede reemplazar las cabeceras HTTP para todas las directivas (por ejemplo, `frame-ancestors`); Vercel sí recibe esas cabeceras desde `vercel.json`.

**Comparación observada:** el dominio de producción actual (`juego-nuevo-redchat1.vercel.app`) respondió HTTP 200 y entregó HSTS, pero no CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` ni `Permissions-Policy`. El preview de la rama respondió HTTP 200 y sí entregó todas esas cabeceras.

**Límite:** no se modificó producción. La configuración `vercel.json` solo tendrá efecto allí después de integrar el cambio; no afecta GitHub Pages.

## Comprobaciones realizadas en esta fase

- Se compiló sintácticamente `app.js` con un parser de JavaScript: sin errores.
- Se ejecutó el arranque completo de la aplicación en un DOM simulado con una partida de prueba; la carga y el renderizado de tablero, política, elecciones, créditos y empresas finalizaron sin excepciones.
- Se probaron partidas manipuladas con HTML en nombres, bloques inválidos, porcentajes malformados, claves de prototipo y valores no numéricos; la carga se normalizó y el renderizado terminó sin crear HTML a partir del bloque político.
- Se probaron JSON corruptos y guardados superiores a 1 MB; ambos se rechazaron y el estado volvió a los valores predeterminados.
- Se probaron de forma aislada los normalizadores con datos de prueba que incluían claves de prototipo peligrosas y valores de porcentaje malformados.
- Se comprobó que las claves peligrosas y métodos heredados no se copian al objeto saneado.
- Se comprobó que los valores electorales malformados se normalizan y que la ruta de error restablece el estado predeterminado.
- Se confirmó que el porcentaje malformado se convierte en un valor numérico acotado y no se conserva como HTML.
- Se verificó que la rama de auditoría contiene los cambios y que la rama principal no se modificó.
- El preview de Vercel respondió HTTP 200 y sirvió `app.js` como `application/javascript`.
- Se inspeccionaron las cabeceras reales del preview y se confirmaron CSP, HSTS, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` y `Permissions-Policy`.

Estas comprobaciones no equivalen a ejecutar la aplicación en un navegador real, ni sustituyen una prueba de penetración.

## Próximas pruebas obligatorias

1. Abrir una copia de la aplicación en escritorio y móvil.
2. Continuar una partida normal existente y comprobar que se conserva.
3. Crear una partida nueva y avanzar varios trimestres.
4. Verificar el guardado y recuperación de PASO y escrutinio general.
5. Probar guardados corruptos, sobredimensionados y con estructuras anidadas inesperadas.
6. Confirmar que nombres y campos manipulados se muestran como texto y no ejecutan HTML.
7. Verificar cabeceras HTTP del dominio publicado.
8. Revisar permisos y protección de ramas en GitHub.
9. Antes de la nube, diseñar autorización por propietario, protección CSRF según el mecanismo de sesión, límites de frecuencia, versionado de guardados, auditoría de eventos y recuperación.

## Límites

- No se realizó una prueba de penetración contra el sitio publicado.
- Se verificaron cabeceras del dominio de producción Vercel y del preview; no se verificaron las del alojamiento GitHub Pages.
- No se ejecutó la aplicación en un navegador con inspección de consola; el preview se comprobó mediante respuestas HTTP.
- No se pudo ejecutar una batería E2E en un navegador real; el renderizado se comprobó con un DOM simulado.
- No se modificó la rama `main`, la publicación, cuentas ni partidas del usuario.
- Los cambios permanecen aislados hasta revisión y pruebas funcionales.
