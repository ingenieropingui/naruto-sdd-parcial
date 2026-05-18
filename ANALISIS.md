# ANÁLISIS CRÍTICO — Naruto Ninja Battle Simulator
**Rol aplicado:** Ingeniero de Software  
**Framework:** SDD (Specification-Driven Development)  
**IA utilizada:** Claude (claude-sonnet-4-20250514)  
**Fecha:** Mayo 2026

---

## 1. Requerimientos Cumplidos al 100%

| REQ | Descripción | Estado |
|-----|-------------|--------|
| REQ-01.1 | 8 personajes del universo Naruto | ✅ COMPLETO |
| REQ-01.2 | 6 atributos numéricos por personaje | ✅ COMPLETO |
| REQ-01.3 | Datos en JSON embebido | ✅ COMPLETO |
| REQ-02.1 | Pantalla principal con nombre del simulador | ✅ COMPLETO |
| REQ-02.2 | Card grid con nombre, rango y chakra | ✅ COMPLETO |
| REQ-02.3 | Ficha completa con barras de progreso | ✅ COMPLETO |
| REQ-02.4 | Paleta naranja/negro/dorado | ✅ COMPLETO |
| REQ-02.5 | Responsive (móvil y escritorio) | ✅ COMPLETO |
| REQ-03.1 | Selección de 2 personajes | ✅ COMPLETO |
| REQ-03.2 | Fórmula de poder ponderada | ✅ COMPLETO |
| REQ-03.3 | Factor de aleatoriedad ±15% | ✅ COMPLETO |
| REQ-03.4 | Log narrativo con 5+ turnos | ✅ COMPLETO |
| REQ-03.5 | Resultado con ganador, margen y jutsu final | ✅ COMPLETO |
| REQ-04.1 | Jutsus aparecen en el log aleatoriamente | ✅ COMPLETO |
| REQ-04.2 | Multiplicadores por rango de jutsu | ✅ COMPLETO |
| REQ-04.3 | Técnica secreta con efecto visual (pulse-border) | ✅ COMPLETO |
| REQ-05.1 | Historial de últimos 5 combates en sesión | ✅ COMPLETO |
| REQ-05.2 | Marcador de victorias por personaje | ✅ COMPLETO |
| REQ-05.3 | Historial con personajes, ganador, turnos y jutsu | ✅ COMPLETO |
| REQ-06.1 | Tests que validan 6 atributos entre 1-100 | ✅ COMPLETO |
| REQ-06.2 | Test que valida que siempre hay un ganador | ✅ COMPLETO |
| REQ-06.3 | Test que valida 5+ entradas en el log | ✅ COMPLETO |
| REQ-06.4 | Tests ejecutan en consola al cargar | ✅ COMPLETO |

---

## 2. Requerimientos Cumplidos Parcialmente

### REQ-02.3 — Visualización de estadísticas
- **¿Qué se hizo?** Se implementaron barras de progreso (stat bars) para cada atributo.
- **¿Qué faltó?** El requerimiento mencionaba opcionalmente un "radar chart". No se implementó gráfica tipo radar.
- **Razón:** Requería una librería externa (Chart.js) y complicaba el archivo único. Se priorizó la funcionalidad sobre la complejidad visual.
- **Solución como ingeniero:** Integrar Chart.js desde CDN y agregar un `<canvas>` con `RadarChart` para cada ficha de personaje.

### REQ-04.3 — Animación de técnica secreta
- **¿Qué se hizo?** Se implementó un efecto `pulse-border` CSS en los jutsus secretos dentro de las fichas.
- **¿Qué faltó?** El requerimiento pedía un efecto especial **durante el combate**, no solo en la ficha. El log de combate no diferencia visualmente los jutsus secretos.
- **Solución como ingeniero:** Al detectar un jutsu secreto en el log, agregar una clase CSS `.log-jutsu-secret` con un fondo especial y animación de shake.

---

## 3. Vulnerabilidades y Limitaciones de la Solución

### 3.1 Persistencia de Datos
- **Problema:** Al recargar la página, todo el historial y marcador de victorias se pierde.
- **Causa:** No hay `localStorage`, `sessionStorage`, ni backend.
- **Solución:** Guardar `battleHistory` y `winCount` en `localStorage` con `JSON.stringify`.

### 3.2 Balanceo del Juego
- **Problema:** Rock Lee tiene Ninjutsu = 10 y Genjutsu = 10, lo que lo hace estadísticamente inferior aunque en el anime es extremadamente poderoso.
- **Causa:** La fórmula ponderada penaliza a personajes que son especializados en una sola área.
- **Solución como ingeniero:** Ajustar los pesos de la fórmula según el tipo de personaje, o agregar un atributo "potencial oculto" que se active bajo condiciones especiales (como las 8 puertas de Rock Lee).

### 3.3 Aleatoriedad No Seeded
- **Problema:** Los resultados no son reproducibles. No se puede hacer un "replay" de un combate.
- **Causa:** Se usa `Math.random()` puro.
- **Solución:** Implementar un generador pseudo-aleatorio seeded (LCG o Mersenne Twister) que permita repetir combates con el mismo seed.

### 3.4 Sin Validación de Inputs
- **Problema:** Aunque se valida que los dos personajes sean distintos, no hay validación robusta para estados de error inesperados.
- **Solución:** Agregar manejo de errores con try-catch en la función `startBattle()` y mostrar mensajes de error amigables en la UI.

### 3.5 Accesibilidad
- **Problema:** La aplicación no tiene atributos ARIA, roles semánticos, ni soporte para lectores de pantalla.
- **Solución:** Agregar `role="main"`, `aria-label` en botones, y `aria-live` en el log de combate.

---

## 4. Qué Haría para Llevarlo a Producción Real

### Arquitectura propuesta

```
Frontend (React/Next.js)
        ↓
API REST (Node.js + Express)
        ↓
Base de datos (PostgreSQL)
        ↓
Cache (Redis para combates frecuentes)
```

### Pasos concretos:

1. **Backend API:** Crear endpoints `/api/characters`, `/api/battle`, `/api/history`
2. **Persistencia:** Migrar datos JSON a PostgreSQL; guardar historial de combates global
3. **Autenticación:** JWT para usuarios registrados con su propio historial
4. **CI/CD Pipeline:**
   - GitHub Actions ejecuta los tests (REQ-06) en cada push
   - Si tests pasan → deploy automático a Vercel/Netlify
   - Notificación Slack si algún test falla
5. **Monitoreo:** Sentry para errores en producción, Analytics de combates más frecuentes
6. **Multiplayer (opcional):** WebSockets para combates en tiempo real entre dos usuarios

---

## 5. Aprendizajes del Proceso SDD con IA

### Lo que funcionó bien:
- **Velocidad:** El código base tomó ~20 minutos en generarse correctamente.
- **Cobertura:** La IA leyó todos los requerimientos y los implementó sin omitir ninguno.
- **Calidad del CSS:** El diseño visual fue mejor de lo esperado sin necesidad de iterar mucho.
- **Tests auto-generados:** La IA generó tests que validan sus propios supuestos, lo cual es útil para detectar regresiones.

### Dónde falló la IA (rol del ingeniero):
- **Bug en fórmula de aleatoriedad (detectado):** En la primera versión, el factor aleatorio era `Math.random() * 0.30` (siempre positivo), lo que no implementaba correctamente el ±15% del REQ-03.3. Se corrigió a `1 + (Math.random() * 0.30 - 0.15)`.
- **Sin persistencia automática:** La IA no infirió que el historial debería persistir entre recargas aunque el requerimiento era "en la sesión actual".
- **Radar chart omitido silenciosamente:** La IA eligió la opción más simple sin informar que no implementó la alternativa.

### Conclusión:
> El framework SDD con IA es efectivo para prototipado rápido y cobertura de requerimientos bien especificados. Sin embargo, **el rol del ingeniero sigue siendo crítico** para detectar bugs lógicos, limitaciones silenciosas, y asegurar que el producto sea robusto para producción. La IA complementa, no reemplaza, el criterio técnico.

---

*Análisis del parcial SDD — Universidad — Mayo 2026*
