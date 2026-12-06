# RN — plan de pruebas de seguridad y regresión

Este plan debe ejecutarse sobre una copia de prueba de la rama de auditoría. No probar con la única partida importante del usuario ni con datos reales de cuenta.

## A. Integridad de guardados locales

- [ ] Una partida válida existente se puede continuar sin perder economía, gobierno, provincias ni historial.
- [ ] Una partida nueva se puede crear y guardar.
- [ ] El guardado de PASO conserva precandidatos, votos, avance, pausa y reanudación.
- [ ] El escrutinio general conserva candidatos, votos, avance y estado de balotaje.
- [ ] Un JSON inválido no bloquea la pantalla inicial.
- [ ] Si una validación falla a mitad de la carga, el estado en memoria vuelve a los valores predeterminados sin mezclar datos parciales.
- [ ] Un guardado mayor de 1 MB se rechaza sin congelar la interfaz.
- [ ] Las estructuras profundas o con demasiadas claves/arreglos se limitan sin ejecutar código.
- [ ] Las claves `__proto__`, `prototype`, `constructor`, `toString` y `valueOf` no se copian al estado saneado.

## B. Pruebas de inyección en contenido

En una copia descartable del guardado, probar los siguientes campos con texto que parezca HTML, sin usar datos personales:

- [ ] Nombre del partido.
- [ ] Nombre del candidato y vicepresidente.
- [ ] Nombre de coalición y bloque político.
- [ ] Nombres de ministros y empresas.
- [ ] Nombre de candidatos y partidos dentro de resultados electorales.
- [ ] Notas del último proyecto legislativo e historial.

Resultado esperado: el contenido se muestra como texto o se rechaza/normaliza. No debe crear elementos HTML ni ejecutar manejadores de eventos.

## C. Límites numéricos

- [ ] Porcentajes de escrutinio menores de 0 o mayores de 100 se limitan.
- [ ] Valores no numéricos en conteos y votos se convierten a valores seguros.
- [ ] Años, índices de distrito y totales extremos se limitan.
- [ ] Los anchos de barras y elementos de progreso no reciben texto arbitrario.
- [ ] La simulación no se rompe con una partida parcialmente dañada.

## D. Regresión funcional

- [ ] Escritorio: lobby, tablero, economía, política, provincias y empresas.
- [ ] Móvil: navegación, botones, formularios, gráficos y modales.
- [ ] Guardar, recargar, continuar, exportar y recuperar respaldo.
- [ ] Avanzar varios trimestres y comprobar que los balances siguen coherentes.
- [ ] Comprobar que los créditos conservan principal, plazo y amortización después de recargar.
- [ ] Comprobar que las empresas privadas conservan sector, rentabilidad base y producción después de recargar.
- [ ] Comprobar que el balance de pagos y los gráficos macroeconómicos conservan sus datos después de recargar.
- [ ] PASO, selección de fórmula, campaña general, escrutinio y balotaje.

## E. Revisión de despliegue y nube futura

- [ ] Verificar cabeceras HTTP reales del sitio publicado.
- [ ] Revisar CSP compatible con scripts/estilos inline antes de endurecerla.
- [ ] Revisar protección de ramas, permisos y configuración de GitHub Pages.
- [ ] Para la nube: autorización por propietario en cada lectura/escritura, sesiones seguras, CSRF según el mecanismo de autenticación, límites de frecuencia, registro de eventos, versionado y restauración de partidas.

## Criterio de aprobación

No fusionar ni publicar hasta completar A-D, revisar los cambios manualmente y confirmar que no se rompe ninguna partida válida. E debe completarse antes de habilitar cuentas o sincronización en producción.
