[Read this page in English](README.en.md)

# Un robot que explora interiores y dibuja su mapa

Es la tesis de Ingeniería Civil Electrónica sobre un robot pequeño que recorre solo un recinto cerrado.

![Vista lateral del prototipo: un robot negro de base redondeada con un sensor encima.](figures/05-implementation/prototype-left-side.jpg)

## La idea en un minuto

Quieres el mapa de una sala y no hay ninguno. Alguien tendría que medirla a mano o manejar un robot por toda ella.

El prototipo de esta tesis lo intenta solo:

1. **🤖 Explora** las zonas que todavía no conoce.
2. **🗺️ Dibuja** el mapa mientras avanza.
3. **✅ Termina** cuando no encuentra más zonas por conocer.

![El robot recorre el interior, dibuja un mapa y termina cuando ya no le queda zona por conocer.](docs/images/what-the-robot-does.es.svg)

En las pruebas reales, cinco de seis exploraciones produjeron un mapa válido. Son pocas repeticiones, así que no prueban que funcione siempre.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Tesis | El trabajo escrito con el que se termina una carrera. |
| Prototipo | La primera versión construida, para probar la idea. |
| LiDAR | Un sensor que mide distancias con un láser. |
| ROS 2 | Un conjunto de programas libres para construir robots. |
| LaTeX | Un sistema para escribir documentos como texto y convertirlos en PDF. |

## Inicio rápido

Para leer la tesis no instalas nada: abre [el PDF entregado](docs/submitted/thesis-corrected-v2.pdf). La presentación y el guion de la defensa están en [docs/defense/final](docs/defense/final).

Para compilar el PDF necesitas [Git](https://git-scm.com/downloads), [Git LFS](https://git-lfs.com/), una distribución de TeX con XeLaTeX (MiKTeX o TeX Live) y la letra Arial. En Windows también se usa Strawberry Perl.

```bash
git clone https://github.com/SVN11X/doc_tesis
cd doc_tesis
git lfs pull
latexmk -r content/latexmkrc -cd content/main.tex
```

Al terminar aparece `main.pdf` en la carpeta `content`.

## Un paso más: qué pasa por dentro

![Un sensor láser mide las distancias, un computador pequeño arma el mapa y decide, y una placa mueve las ruedas.](docs/images/how-it-works.es.svg)

Un sensor láser mide las distancias. Un computador pequeño, una Raspberry Pi 4, arma el mapa con ROS 2 y elige el siguiente destino. Una placa Arduino Nano mueve las ruedas. Antes de las pruebas reales hay una copia del robot en un simulador.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver las carpetas, la compilación y la nota de la defensa | [Referencia (en inglés)](docs/reference.md) |
| Entender cómo se compila | [Cómo funciona (en inglés)](docs/how-it-works.md) |
| Ver el código del robot | [ros2-indoor-exploration-robot](https://github.com/SVN11X/ros2-indoor-exploration-robot) |
| Entender la tesis de forma interactiva | [tesis_explain](https://svn11x.github.io/tesis_explain/) |

## Contribuir

Abre una tarea en la pestaña Issues. Las reglas están en [AGENTS.md](AGENTS.md).

## Licencia

[CC BY 4.0](LICENSE), que permite compartir y adaptar el material si citas al autor. Las imágenes de terceros tienen sus propias condiciones, descritas en los [créditos](docs/credits.md).
