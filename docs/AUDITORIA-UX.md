# Auditoría y Rediseño UX/UI - Formulario de Inscripción

## 1. Evaluación con las 5 Heurísticas de Nielsen

| Heurística | Problema en la pantalla original | Solución aplicada en el rediseño |
| :--- | :--- | :--- |
| **1. Visibilidad del estado del sistema** | Al enviar el formulario o borrar datos, no había confirmación visual clara del proceso. | Se agregó un contenedor dinámico (`role="status"`) que muestra mensajes de estado ("Enviando...", "Inscripción exitosa", "Formulario limpio") y deshabilita el botón mientras procesa. |
| **2. Coincidencia entre el sistema y el mundo real** | Etiquetas genéricas, sin ejemplos de formato y textos poco claros para el estudiante. | Se usó lenguaje cercano ("Inscríbete al taller", "Elige un taller") y `placeholder` con ejemplos reales (`nombre@tecsup.edu.pe`, `999 888 777`). |
| **3. Control y libertad del usuario** | El botón de limpiar borraba toda la información de golpe sin advertencia previa. | Se implementó una ventana de confirmación (`confirm()`) antes de ejecutar el `reset` para permitir cancelar la acción destructiva. |
| **4. Consistencia y estándares** | Estilos desordenados, fuentes por defecto y falta de jerarquía visual en botones y campos. | Se definieron variables globales en `:root`, un único `<h1>`, espaciado uniforme (`16px`) y diferenciación visual entre botón principal y secundario. |
| **5. Prevención de errores** | Permitía intentar enviar datos incompletos sin guiar al usuario sobre qué corregir. | Se validan los campos obligatorios (`required`), se bloquea el envío vacío, se marcan en rojo los errores y se enfoca automáticamente el primer campo inválido. |

## 2. Aplicación de Leyes de Usabilidad

* **Ley de Fitts:** Se aumentó el área interactiva de todos los campos de entrada (`input`, `select`) y botones a una altura mínima de `44px` (`min-height: 44px`), facilitando el clic tanto en escritorio como en pantallas táctiles.
* **Ley de Hick:** Se redujo la carga de decisión organizando los 12 talleres disponibles en tres categorías claras mediante etiquetas `<optgroup>` (*Control de versiones*, *Desarrollo web* y *Diseño y calidad*).
* **Ley de Miller:** Se dividió el formulario en dos bloques lógicos y cortos usando `<fieldset>` (*1. Tus datos* con 3 campos y *2. Tu taller* con 1 selector), evitando saturar la memoria de trabajo del usuario.

## 3. Evidencia de Accesibilidad (Lighthouse)

* **Después del rediseño:** Puntaje superior a 90 puntos (contraste mayor a 4.5:1, etiquetas `<label>` vinculadas, atributo `alt` en la imagen y navegación completa con teclado `Tab` y `Enter`).
