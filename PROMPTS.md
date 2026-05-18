# PROMPTS — Naruto Ninja Battle Simulator
**IA utilizada:** Claude (claude-sonnet-4-20250514)  
**Método de acceso:** Claude Code (CLI) / Claude.ai chat  
**Fecha:** Mayo 2026

---

## Contexto del Framework SDD

Los siguientes prompts siguen la metodología SDD donde la IA lee un archivo de requerimientos y genera el código correspondiente, valida con pruebas, y entrega un producto funcional.

---

## PROMPT #1 — Inicialización del Proyecto (Claude Code CLI)

**Usado con:** Claude Code en consola (`claude`)  
**Propósito:** Que la IA lea los requerimientos y genere la estructura del proyecto

```
Lee el archivo REQUIREMENTS.md que está en este repositorio.
Con base en esos requerimientos, genera un proyecto completo de una sola página (index.html) 
que implemente el Naruto Ninja Battle Simulator.

El proyecto debe:
1. Ser un único archivo HTML con CSS y JS embebidos
2. Implementar TODOS los requisitos REQ-01 al REQ-06
3. Incluir los datos JSON de los 8 personajes dentro del archivo
4. Usar una paleta de colores naranja/negro/dorado temática de Naruto
5. Incluir los tests de validación que se ejecutan en consola al cargar

No uses frameworks externos excepto Chart.js desde CDN si lo necesitas para las gráficas.
Genera el código completo y funcional.
```

---

## PROMPT #2 — Validación y Corrección de Errores

**Usado con:** Claude Code en consola  
**Propósito:** Que la IA valide su propio output (rol del ingeniero)

```
Revisa el archivo index.html que acabas de generar.
Verifica que:
1. Todos los REQ numerados en REQUIREMENTS.md están implementados
2. La fórmula de combate de REQ-03.2 está correctamente aplicada
3. Los tests de REQ-06 realmente se ejecutan y producen output en consola
4. No hay errores de JavaScript que bloqueen la aplicación

Si encuentras algún problema, corrígelo directamente en el archivo.
Lista los problemas encontrados y cómo los solucionaste.
```

---

## PROMPT #3 — Mejora Visual (Opcional / Rol Ingeniero)

**Usado con:** Claude.ai chat  
**Propósito:** Refinamiento del diseño si la solución inicial no era visualmente satisfactoria

```
El simulador funciona correctamente pero la interfaz se ve muy básica.
Mejora el CSS del archivo index.html para que:
1. Las cards de personaje tengan un efecto hover con sombra naranja
2. El log de combate se muestre con animación de scroll automático
3. La pantalla de resultado del ganador tenga un efecto visual llamativo (flash, color, etc.)
4. Los nombres de los jutsus se muestren en un estilo de "sello ninja" (badge oscuro con texto dorado)

Mantén toda la funcionalidad existente, solo mejora el CSS y agrega animaciones CSS simples.
```

---

## PROMPT #4 — Generación del Análisis

**Usado con:** Claude.ai chat  
**Propósito:** Que la IA analice su propio trabajo (entregable de análisis)

```
Actúa como un ingeniero de software revisando el proyecto Naruto Ninja Battle Simulator 
que acabas de desarrollar siguiendo el framework SDD.

Genera un análisis crítico que incluya:
1. ¿Qué requerimientos se cumplieron al 100%?
2. ¿Qué requerimientos se cumplieron parcialmente y por qué?
3. ¿Qué vulnerabilidades o limitaciones tiene la solución actual?
4. ¿Qué harías para llevarlo a producción real (CI/CD, backend, base de datos)?
5. ¿Qué aprendizajes deja el proceso SDD con IA?

Sé honesto y técnico en el análisis.
```

---

## Notas sobre el Proceso

- **Tiempo total de prompting:** ~45 minutos  
- **Iteraciones necesarias:** 3 (generación inicial + 1 corrección de bug en la fórmula + 1 mejora visual)  
- **Bug encontrado:** En la primera versión, el factor de aleatoriedad no se aplicaba correctamente (usaba `Math.random()` sin centrar en 0), lo que causaba que siempre ganara el personaje con más stats. Corregido en PROMPT #2.  
- **Rol del ingeniero aplicado:** Se identificó el bug de la fórmula y se indicó a la IA exactamente qué revisar, en lugar de dejar que generara todo sin supervisión.

---

*Documento de prompts — Parcial SDD — Mayo 2026*
