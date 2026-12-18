# Guía interactiva: reparar una cisterna Fominaya que pierde agua

**[Ver la guía en vivo →](https://migueldmcs.github.io/cisterna-fominaya/)**

Una guía web, paso a paso, para arreglar un problema muy común en casa: **después de tirar de la cadena, la cisterna sigue soltando agua a la taza** hasta que se vuelve a llenar. Parte de un diagnóstico real (una válvula de descarga Fominaya con óxido y cal en la junta). Lo convertí en una página que explica la reparación con un dibujo animado de la cisterna en corte.

![Captura de la guía: paso 2, sacar la campana de la válvula](docs/captura.png)

## Qué hace

- **Dibujo en corte de la cisterna y la taza (SVG).** Cada pieza se puede tocar o enfocar con el teclado para ver qué es y si es la que falla: grifo de llenado, válvula Fominaya, campana, junta, asiento, sedimento, tornillos y llave de paso.
- **El dibujo cambia con cada paso.** La llave gira y la cisterna se vacía, la campana sale con su cuarto de vuelta, el sedimento desaparece al limpiar y el colorante tiñe el agua en la prueba final.
- **Ayuda para decidir.** Según cómo esté la junta, te dice si basta con limpiarla o hay que cambiarla. Si hay humedad bajo los tornillos, te dice que los cambies.
- **Temporizador de 20 minutos** para la prueba del colorante. Si aparece color, te lleva al plan B.
- **Lista de comprobación por paso**, con barra de progreso que se guarda en el navegador (`localStorage`).
- **Versión completa en texto**, lista para imprimir.
- Funciona en móvil, se puede usar con teclado (flechas ← → para cambiar de paso) y respeta `prefers-reduced-motion`.

## Los pasos

| | Paso | Qué se hace |
|---|---|---|
| ? | Diagnóstico | El grifo de llenado está bien. La fuga está en la válvula de descarga Fominaya, por suciedad entre la junta y el asiento. |
| 1 | Cerrar y vaciar | Cerrar la llave de paso, descargar y secar con una esponja. |
| 2 | Sacar la campana | Un cuarto de vuelta antihorario y tirar hacia arriba (cierre de bayoneta). No tocar el clip rojo. |
| 3 | Revisar la junta | Limpiarla (vinagre si tiene cal) o cambiarla (2–5 €). |
| 4 | Limpiar | Asiento liso y sin restos. Cisterna entera con vinagre o antical. |
| 5 | Montar y probar | Varias descargas y prueba del colorante durante 20 min. |
| B | Si no se arregla | Campana de recambio Fominaya (10–20 €), sin desmontar la cisterna. |
| + | Tornillos | Si hay humedad debajo, cambiar tornillos y juntas (unos 5 €). |

## Cómo está hecho

- **Un solo archivo `index.html`**, sin frameworks ni compilación: HTML, CSS y JavaScript.
- El dibujo es un **SVG escrito a mano**. Cada paso le pone al SVG unas clases de estado (`s-empty`, `s-lifted`, `s-clean`, `s-dye`…) y las transiciones CSS animan el cambio.
- Todos los textos de los pasos salen de un mismo array de datos en JavaScript. De ahí se generan el panel interactivo y la versión en texto, así no hay contenido duplicado.
- Tipografías: Fraunces, IBM Plex Sans e IBM Plex Mono (Google Fonts).
- Publicado en **GitHub Pages** desde la rama `main`.

## Verlo en local

No hace falta instalar nada: abre `index.html` en el navegador, o sírvelo así:

```bash
python3 -m http.server 8000
```

y entra en <http://localhost:8000>.

## Aviso

Es una guía para una válvula Fominaya de pulsador simple. Si ves piezas rotas en la base o no te ves con ánimo, llama a un fontanero.
