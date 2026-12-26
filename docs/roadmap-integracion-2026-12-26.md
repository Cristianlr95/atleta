# ATLETA · Roadmap de integración, 26/12/2026

## Referencia oficial

- Frontend: `097134cf775a90eee94565194706d0a1491a06bd` ([PR #31](https://github.com/Cristianlr95/atleta-app/pull/31)).
- API: `b16a3e1eff52cff1d0ed07df85e53bd53f8cc617` ([PR #26](https://github.com/Cristianlr95/atleta-server/pull/26)).
- Beta: [aplicación web](https://atleta-beta.pages.dev/). La referencia Git no acredita por sí sola el despliegue de la API o una prueba física.

## Integración selectiva

| Área | Estado |
|---|---|
| Navegación accesible de Partidos | Incorporada y comprobada en Chromium: retorno de foco y transición entre pasos. |
| Social | Controles de propiedad, lectura acotada y búsqueda limitada incorporados. |
| Equipos | Prueba de reversión transaccional ante fallo tardío del fundador. |
| QA | Gate frontend con 448 unitarias y 56 E2E; API 892 casos ejecutados sin fallo (6 omitidos), más tres regresiones dirigidas sobre PostgreSQL aislado. Gates verdes en candidatos y beta. |
| Historial, OVR y diseño existente | Se preservan las versiones publicadas; no se repiten funcionalidades ni se reescribe el balance. |

## Pendientes por prioridad

1. Validar arranque, navegación, teclado/lector de pantalla y flujos autenticados en Android físico. Firma de distribución posterior a QA.
2. Verificar los despliegues, exactitud del artefacto y comportamiento autenticado del entorno beta con datos de prueba autorizados.
3. Completar diseño y operación de push remoto: consentimiento, vínculo instalación-sesión, proveedor, outbox, revocación y prueba física. Mantener desactivado hasta que se complete el gate.
4. Auditar historial de rating/XP/OVR con copia aislada y consolidar métricas de producto sin modificar balances por inferencia.
5. Mantener pruebas reproducibles, documentación actual y revisión selectiva de ramas históricas. No incorporar cambios ya cubiertos o que reviertan mejoras.

Los registros detallados de recuperación y decisiones se conservan en los respectivos repositorios. El código candidato se verificó sin alterar datos de personas reales.
