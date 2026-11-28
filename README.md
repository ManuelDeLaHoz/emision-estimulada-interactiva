# Emisión estimulada interactiva

Simulador web interactivo para enseñar la física de los dispositivos optoelectrónicos y del láser. Modela un **sistema de tres niveles de energía** y permite observar, átomo por átomo y en un medio activo completo, la competencia estadística entre los procesos **radiativos** y **no radiativos**, la **inversión de población** y la aparición del **umbral láser** dentro de una cavidad óptica.

**▶ Demo en línea:** https://manueldelahoz.github.io/emision-estimulada-interactiva/

![Captura del simulador con bombeo, fallas térmicas y cavidad láser activados](docs/captura.png)

---

## Características

- **Panel microscópico (1 átomo):** muestra las transiciones E₁ → E₃ → E₂ → E₁ con flechas, mensajes de estado y la probabilidad de supervivencia en E₂, `P(t) = e^(−t/τ)`. Cuando ocurre una recombinación no radiativa, el panel entra en cámara lenta para que la falla se vea claramente (se puede desactivar).
- **Panel macroscópico (medio activo de 30 átomos):** bombeo, emisión espontánea en cualquier dirección, emisión estimulada coherente (el fotón clon conserva la dirección del incidente), reabsorción y fallas térmicas.
- **Modelo ideal vs real:** con las fallas apagadas la eficiencia interna es del 100 %; al encenderlas, parte de los decaimientos E₂ → E₁ producen calor en vez de luz.
- **Eficiencia medida vs teórica:** el panel de cálculos compara η<sub>int</sub> medida en la simulación con η<sub>int</sub> = τ<sub>nr</sub> / (τ<sub>r</sub> + τ<sub>nr</sub>).
- **Inversión de población:** un indicador se enciende cuando N₂ > N₁, y el gráfico sombrea en verde esos intervalos.
- **Cavidad láser:** espejos con reflectividad ajustable (izquierdo 100 %, derecho variable). Los fotones que viajan a lo largo del eje rebotan y se amplifican. Por debajo del umbral casi no hay haz de salida; por encima, la emisión estimulada domina.
- **Gráfico de poblaciones** N₁, N₂ y N₃, y número de fotones de señal, durante los últimos 30 s.
- **Efectos de sonido (opcionales):** se sintetizan con la Web Audio API, sin archivos de audio.
  - Cada proceso tiene su sonido: un *blip* al absorber el bombeo, un golpecito grave en la relajación térmica, un *ping* en la emisión espontánea, dos *pings* gemelos en la estimulada y un zumbido grave en la falla no radiativa.
  - Con la cavidad encendida suena un tono continuo cuyo volumen sigue al haz de salida, así que el umbral láser también se escucha.
  - En el medio activo los sonidos van en estéreo según la posición del átomo, con menor volumen y un límite de cuántos suenan por segundo.
- **Controles de clase:** pausa, reinicio, velocidad de simulación y atajos de teclado.
- **Diseño adaptable, con los controles siempre a mano:**
  - En computador, proyector o tablet en horizontal, la app ocupa exactamente la ventana, sin desplazamiento: paneles, gráfico, cálculos, parámetros y barra de botones a la vista a la vez.
  - En celular o tablet en vertical, el contenido se desplaza, pero la barra de botones queda fija al pie de la pantalla.
- **Sin dependencias:** es un único archivo `index.html` con HTML, CSS y JavaScript puros.

## Cómo usarlo

### En línea
Abre la [demo en GitHub Pages](https://manueldelahoz.github.io/emision-estimulada-interactiva/).

### En local
```bash
git clone https://github.com/ManuelDeLaHoz/emision-estimulada-interactiva.git
cd emision-estimulada-interactiva
# Abre index.html con doble clic, o sirve la carpeta:
python -m http.server 8000   # y visita http://localhost:8000
```

### Publicar en GitHub Pages
1. En el repositorio, ve a **Settings → Pages**.
2. En *Build and deployment*, elige **Source: Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
4. Tras uno o dos minutos el sitio queda disponible en la URL de la demo.

## Controles

| Control | Atajo | Qué hace |
|---|---|---|
| ⚡ Inyección | `P` | Bombeo continuo con la intensidad elegida |
| 🔥 Fallas R<sub>nr</sub> | `T` | Activa la recombinación no radiativa (modelo real) |
| 🪞 Cavidad | `C` | Coloca los espejos de la cavidad óptica |
| 🔵 Fotón de bombeo | `1` | Dispara fotones de bombeo (E₁ → E₃) |
| 🟢 Fotón semilla | `2` | Dispara un fotón de señal a lo largo del eje óptico |
| 🔇/🔊 Sonido | `M` | Activa o desactiva los efectos de sonido (parte apagado) |
| ⏸ Pausa / ▶ Reanudar | `Espacio` | Congela la simulación |
| ↺ Reiniciar | `R` | Devuelve todos los átomos a E₁ y borra las estadísticas |

| Parámetro | Rango | Por defecto |
|---|---|---|
| Velocidad de simulación | 0,25× – 3× | 1× |
| Intensidad de bombeo | 1 – 40 fotones/s | 6 fotones/s |
| Vida radiativa τ<sub>r</sub> | 0,5 – 5 s | 2 s |
| Vida no radiativa τ<sub>nr</sub> | 0,5 – 20 s | 6 s (η = 75 %) |
| Reflectividad del espejo de salida | 50 – 99 % | 80 % |
| Volumen | 0 – 100 % | 60 % |

> **Nota sobre el sonido:** los navegadores solo permiten reproducir audio después de un clic o una tecla, por eso el sonido parte apagado. En iPhone y iPad el audio web no suena con el interruptor de silencio activado.

## Guía sugerida para la clase

1. **Modelo ideal.** Con las fallas apagadas, dispara un *Fotón de bombeo* y sigue el ciclo E₁ → E₃ → E₂ → E₁. Luego dispara un *Fotón semilla* mientras el átomo está en E₂ para ver la emisión estimulada.
2. **Modelo real.** Enciende las *Fallas térmicas* y compara la η medida con la teórica. Mueve τ<sub>r</sub> y τ<sub>nr</sub> para ver cómo cambia.
3. **Inversión de población.** Activa la *Inyección constante* y sube el bombeo hasta que N₂ supere a N₁.
4. **Umbral láser.** Enciende la *Cavidad*. Compara el haz de salida y la tasa de emisión estimulada por debajo y por encima del umbral. Baja la reflectividad del espejo para subir el umbral.

## Modelo físico

El medio es un sistema de tres niveles:

```
E₃  ──────────   ← el bombeo excita E₁ → E₃
      │  relajación rápida no radiativa (τ₃₂ = 0,2 s) → calor (fonones)
E₂  ──────────   ← nivel metaestable (nivel láser superior)
      │  radiativa: τ_r  (luz)     no radiativa: τ_nr  (calor)
E₁  ──────────   ← fundamental (nivel láser inferior)
```

Ecuaciones de tasa equivalentes (con W<sub>p</sub> la tasa de bombeo y φ la densidad de fotones):

```
dN₃/dt = W_p·N₁ − N₃/τ₃₂
dN₂/dt = N₃/τ₃₂ − N₂/τ_r − N₂/τ_nr − B·φ·(N₂ − N₁)
dN₁/dt = −W_p·N₁ + N₂/τ_r + N₂/τ_nr + B·φ·(N₂ − N₁)
```

Eficiencia cuántica interna:

```
η_int = R_sp / (R_sp + R_nr) = (1/τ_r) / (1/τ_r + 1/τ_nr) = τ_nr / (τ_r + τ_nr)
```

### Implementación
- **Monte Carlo con paso fijo** (Δt = 1/240 s simulados). En cada paso, un átomo excitado decae con probabilidad `1 − e^(−k·Δt)`, donde `k = 1/τ_r + 1/τ_nr`. Esto produce tiempos de vida exponenciales, como en la física real. El canal se elige con probabilidad `k_r / k`.
- **Independiente del monitor:** el tiempo simulado avanza según el tiempo real transcurrido, así que la simulación va igual de rápido a 60 Hz que a 144 Hz.
- **Interacción fotón–átomo:** un fotón ignora al átomo que lo emitió (o al que acaba de estimular) hasta salir de su radio de interacción. Así no se reabsorbe a sí mismo.
- **Tasas:** son promedios sobre los últimos 3 s simulados, expresadas en eventos por segundo simulado.

### Simplificaciones
Es una herramienta didáctica, no un modelo cuantitativo de un dispositivo real:
- Los "átomos" son una red fija de 30 emisores, y los fotones son partículas clásicas con una onda dibujada.
- La sección eficaz es geométrica (un radio de interacción fijo) y no se modelan anchos de línea, polarización ni fase.
- El bombeo es lateral (los fotones entran desde arriba) y solo interactúa con átomos en E₁.
- Para que los procesos se vean, las escalas de tiempo están en segundos y no en nanosegundos ni milisegundos.

## Estructura del proyecto

```
├── index.html        # Simulador completo (HTML + CSS + JS)
├── docs/
│   └── captura.png   # Captura usada en este README
├── LICENSE
└── README.md
```

## Otros simuladores

- [Euler: síntesis de sinusoides](https://manueldelahoz.github.io/euler-sintesis-de-sinusoides/): una sinusoide real como suma de dos exponenciales complejas conjugadas, con espectro bilateral.
- [Fórmula de Euler interactiva](https://manueldelahoz.github.io/formula-de-euler-interactiva/): e^{jθ} en el círculo unitario, con sus partes real e imaginaria.
- [Índice de modulación AM](https://manueldelahoz.github.io/Indice-de-modulacion/): señal AM, detector de envolvente y espectro según el índice de modulación μ.

## Licencia

Distribuido bajo la licencia MIT. Consulta [`LICENSE`](LICENSE).
