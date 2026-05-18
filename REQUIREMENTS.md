# REQUIREMENTS — Proyecto: Naruto Ninja Battle Simulator
**Modalidad:** Individual / Grupal  
**Tema:** Naruto  
**IA utilizada:** Claude (claude-sonnet-4-20250514) vía Claude Code (consola)  
**Framework:** SDD — Specification-Driven Development

---

## Descripción General

Aplicación web interactiva tipo "Ninja Battle Simulator" ambientada en el universo de Naruto Shippuden. El usuario podrá seleccionar personajes, ver sus estadísticas y simular combates basados en atributos canónicos del anime.

---

## REQ-01 — Catálogo de Personajes

- **REQ-01.1** El sistema debe mostrar al menos 8 personajes del universo Naruto (Naruto, Sasuke, Sakura, Kakashi, Itachi, Gaara, Hinata, Rock Lee).
- **REQ-01.2** Cada personaje debe tener los siguientes atributos:
  - Nombre
  - Aldea de origen
  - Rango ninja (Genin / Chunin / Jonin / Kage / S-Rank)
  - Tipo de chakra (Fuego, Agua, Tierra, Viento, Rayo, Yin, Yang)
  - Estadísticas numéricas: Ninjutsu, Taijutsu, Genjutsu, Velocidad, Fuerza, Stamina (escala 1–100)
  - Lista de al menos 3 jutsus con nombre y descripción
  - Imagen representativa (puede ser placeholder o emoji temático)
- **REQ-01.3** El catálogo debe estar disponible como datos JSON embebidos en la aplicación.

---

## REQ-02 — Interfaz Visual

- **REQ-02.1** La aplicación debe tener una pantalla principal con el nombre "Naruto Ninja Battle Simulator".
- **REQ-02.2** Debe existir una sección de selección de personajes tipo "card grid" con al menos nombre, rango y tipo de chakra visible.
- **REQ-02.3** Al seleccionar un personaje se debe mostrar su ficha completa con todas las estadísticas en formato visual (barras de progreso o radar chart).
- **REQ-02.4** Debe tener una paleta de colores temática (naranja, negro, rojo, dorado — colores del universo Naruto).
- **REQ-02.5** La aplicación debe ser responsive (funcionar en móvil y escritorio).

---

## REQ-03 — Simulador de Combate

- **REQ-03.1** El usuario debe poder seleccionar 2 personajes para enfrentarlos (Jugador 1 vs Jugador 2).
- **REQ-03.2** El sistema debe calcular el resultado del combate basado en las estadísticas de ambos personajes usando la siguiente fórmula base:
  ```
  Poder_Total = (Ninjutsu × 0.3) + (Taijutsu × 0.2) + (Genjutsu × 0.2) + (Velocidad × 0.15) + (Fuerza × 0.1) + (Stamina × 0.05)
  ```
- **REQ-03.3** El resultado del combate debe incluir un factor de aleatoriedad (±15%) para simular la incertidumbre del combate.
- **REQ-03.4** Debe mostrarse un log narrativo del combate con al menos 5 turnos detallados.
- **REQ-03.5** El combate debe mostrar quién gana, con margen de victoria y el jutsu final utilizado.

---

## REQ-04 — Sistema de Jutsus

- **REQ-04.1** Durante el combate simulado, los jutsus de cada personaje deben aparecer en el log de combate de forma aleatoria.
- **REQ-04.2** Cada jutsu tiene un multiplicador de daño:
  - Jutsus de rango D/C: ×1.0
  - Jutsus de rango B: ×1.3
  - Jutsus de rango A: ×1.6
  - Jutsus de rango S: ×2.0
- **REQ-04.3** Debe haber al menos un jutsu "técnica secreta" por personaje con animación visual o efecto especial en la UI.

---

## REQ-05 — Historial y Estadísticas

- **REQ-05.1** La aplicación debe guardar el historial de los últimos 5 combates realizados en la sesión.
- **REQ-05.2** Debe mostrarse un marcador de victorias por personaje en la sesión actual.
- **REQ-05.3** El historial debe indicar: personajes enfrentados, ganador, duración del combate (turnos) y jutsu final.

---

## REQ-06 — Pruebas (Validación SDD)

- **REQ-06.1** El código debe incluir una función de test que valide que todos los personajes tienen los 6 atributos numéricos definidos y con valores entre 1 y 100.
- **REQ-06.2** Debe existir un test que valide que la fórmula de combate produce siempre un ganador (sin empates exactos tras aplicar aleatoriedad).
- **REQ-06.3** Debe existir un test que valide que el log de combate genera mínimo 5 entradas por combate.
- **REQ-06.4** Los resultados de las pruebas deben mostrarse en consola al cargar la aplicación.

---

## Restricciones Técnicas

- Lenguaje: HTML5 + CSS3 + JavaScript (Vanilla o React)
- Sin backend — toda la lógica es frontend
- Sin dependencias externas obligatorias (puede usarse Chart.js desde CDN)
- El archivo principal debe llamarse `index.html`
- Debe funcionar abriendo el archivo localmente en un navegador

---

## Entregables del Parcial

1. ✅ Este archivo `REQUIREMENTS.md` (lista de requerimientos)
2. ✅ `PROMPTS.md` (prompts utilizados e IA empleada)
3. ✅ `index.html` (resultado funcional generado por IA)
4. ✅ `ANALISIS.md` (análisis crítico del resultado)

---

*Generado como parte del parcial SDD — Universidad — Mayo 2026*
