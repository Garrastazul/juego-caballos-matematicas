# Hipódromo Matemático

Juego educativo de cálculo mental hecho con Python y Pygame. Cada respuesta correcta hace avanzar a tu caballo y cada error lo hace retroceder. Las respuestas y sus tiempos se guardan en una base de datos SQLite para poder analizar el progreso.

## Características

- **Dos modos de juego:**
  - *2 jugadores:* competición en el mismo teclado.
  - *Jugador fantasma:* el Jugador 2 compite contra un rival que imita su precisión y su tiempo medio históricos.
- **Dificultad adaptativa** en tres niveles, según la precisión en las últimas 20 respuestas (más del 60 % sube al nivel medio; más del 85 %, al difícil).
- **Bonificación por racha:** encadenar aciertos hace avanzar más.
- **Ejercicios:** porcentaje de un número, descuentos, aumentos porcentuales y división por 10, 100 o 1000.
- **Registro de resultados** en SQLite.

## Instalación

Requiere Python 3.

```bash
git clone https://github.com/Garrastazul/juego-caballos-matematicas.git
cd juego-caballos-matematicas
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install pygame Pillow
python carrera_caballos.py
```

Ejecuta el juego desde la carpeta del proyecto para que encuentre las imágenes y los sonidos.

## Controles

| Jugador | Escribir | Borrar | Confirmar |
|---|---|---|---|
| Jugador 1 | Números de la fila superior | Retroceso | Intro |
| Jugador 2 | Teclado numérico | Supr | Intro del teclado numérico |

En el modo fantasma se usan los controles del Jugador 2, por lo que hace falta teclado numérico. Al terminar una carrera, pulsa `Esc` para volver al menú.

## Configuración

En `config.json` se pueden cambiar, entre otros, el tamaño de la ventana, la longitud de la carrera (`NUM_OPERACIONES`) y el nombre de la base de datos (`DB_NAME`).

## Datos

La base de datos se crea automáticamente al ejecutar el juego y no se incluye en el repositorio. La tabla `operaciones` guarda:

| Columna | Contenido |
|---|---|
| `jugador` | Identificador genérico (`JUGADOR 1` o `JUGADOR 2`) |
| `operacion` | Enunciado |
| `respuesta_jugador`, `respuesta_correcta` | Respuesta dada y esperada |
| `es_correcta` | Acierto o error |
| `dificultad`, `subzona` | Nivel de dificultad |
| `tiempo_ms` | Tiempo de respuesta |
| `timestamp` | Fecha y hora (UTC) |

## Licencia

Consulta el archivo [LICENSE](LICENSE).
