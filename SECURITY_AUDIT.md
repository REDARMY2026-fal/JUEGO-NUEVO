# Reconstrucción Nacional — revisión inicial de seguridad

**Fecha:** 2026-12-06  
**Base revisada:** `main`, archivo `index.html`  
**Rama de trabajo:** `audit/security-review-2026-12-06`  
**Alcance:** revisión estática inicial. No es una auditoría de penetración ni una certificación de seguridad.

## Arquitectura observada

- La aplicación es un sitio estático de una sola página, concentrado en `index.html`.
- El estado de juego se guarda en el navegador mediante `localStorage` con la clave `rn_save_v1`; existe además un respaldo local `rn_previous_save_v1`.
- En el archivo revisado no se observan llamadas `fetch`, `XMLHttpRequest`, `eval` ni `Function`.
- No se observan endpoints de servidor ni autenticación vinculada al juego en esta versión.
- Por tanto, las partidas actuales son locales al navegador y no pueden considerarse datos confiables del servidor ni sincronizarse entre dispositivos.

## Hallazgos iniciales

### H-01 — La partida es modificable desde el cliente
**Severidad:** alta para cualquier futura función competitiva o de guardado en la nube; informativa para el modo local actual.

El estado completo reside en `localStorage`, que el propio usuario puede inspeccionar y modificar desde su navegador. Los valores del cliente no deben usarse para validar resultados, permisos, moneda, elecciones ni propiedad de partidas en un futuro backend.

**Recomendación:** al incorporar cuentas y nube, validar en servidor cada operación y cada transición de estado; asociar cada partida a un usuario autenticado; nunca confiar en importes, votos o permisos enviados por el cliente.

### H-02 — Validación incompleta de estructuras guardadas
**Severidad:** media.

`readSave()` analiza JSON y normaliza varios campos numéricos y algunos estados, pero combina el objeto parseado con los valores por defecto mediante una asignación superficial. Las estructuras anidadas (por ejemplo, gabinete, coalición, historial, empresas y objetos electorales) requieren validación explícita de forma, tipo, longitud y rangos.

**Recomendación:** definir un esquema versionado de guardado; validar cada propiedad anidada; limitar tamaño del archivo; rechazar o reparar estructuras inválidas sin romper la partida.

### H-03 — Interpolación HTML sin escape en un campo dinámico
**Severidad:** baja en el escenario actual; debe corregirse antes de admitir partidas importadas o sincronizadas.

En el renderizado de la coalición, `p.bloc` se insertaba directamente en `innerHTML`. El valor procede del estado guardado y no estaba escapado, a diferencia de otros campos cercanos.

**Corrección aplicada en esta rama:** se cambió la interpolación a `escapeHTML(p.bloc)`.

### H-04 — Uso extensivo de `innerHTML`
**Severidad:** media como superficie de mantenimiento.

Se identificaron 42 asignaciones a `innerHTML`. Muchas interpolaciones visibles ya usan `escapeHTML`, pero cada nuevo campo dinámico debe revisarse. Los valores de atributos, estilos y texto requieren validación contextual; el escape HTML genérico no sustituye validaciones específicas para CSS, URLs o atributos.

**Recomendación:** preferir `textContent` y creación de nodos DOM para datos dinámicos; mantener una función de escape para los casos inevitables; añadir pruebas para nombres de candidatos, partidos, ministros, municipios y demás datos personalizados.

### H-05 — No hay controles de seguridad de servidor en el sitio estático
**Severidad:** pendiente de configuración de despliegue.

La revisión del HTML no permite confirmar las cabeceras HTTP que entrega GitHub Pages. No se debe asumir que CSP, HSTS, protección anti-iframe, MIME sniffing o políticas de referencia estén configuradas.

**Recomendación:** verificar las cabeceras reales del dominio publicado. Configurar las protecciones compatibles con el alojamiento. Diseñar una CSP compatible con el HTML actual (que contiene CSS y JavaScript inline) antes de aplicarla en modo estricto.

## Prioridades antes de la nube

1. Definir backend y modelo de amenazas para cuentas y partidas.
2. Implementar autorización por propietario en todas las operaciones de lectura y escritura.
3. Validar el estado del juego en servidor y versionar el formato de guardado.
4. Añadir protección CSRF cuando corresponda al mecanismo de sesión elegido.
5. Añadir límites de tamaño y frecuencia, registro de eventos de seguridad y recuperación de partidas.
6. Eliminar o reducir `innerHTML` dinámico y probar entradas maliciosas.
7. Verificar cabeceras HTTP y política CSP en el dominio real.
8. Incorporar pruebas automatizadas de validación, permisos, XSS y recuperación.

## Límites de esta revisión

- No se ejecutó una prueba de penetración.
- No se probaron cabeceras del dominio publicado.
- No se revisó infraestructura de GitHub ni permisos de cuenta.
- No se dispone de una suite de tests automatizados para esta página.
- No se modificó `main`; la corrección está únicamente en la rama de auditoría.
- No se accedió ni modificó ninguna partida del usuario.

## Criterio de publicación

No integrar esta rama ni publicar cambios hasta revisar el diff, probar el flujo completo de campaña/partida en escritorio y móvil, y confirmar que la corrección no afecta al renderizado.
