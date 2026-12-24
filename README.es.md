# IA en el bolsillo

[![IA en el bolsillo](guia/assets/banner-es.jpg)](https://inematds.github.io/ia-no-bolso/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Cuando usas la IA de una aplicación común, la pregunta sale del celular y llega al servidor de una empresa. **IA en el bolsillo** es lo contrario: un modelo pequeño y abierto (LFM3 1.7B, en una versión sin censura) que descargas una vez y funciona dentro del dispositivo, incluso en modo avión. Sirve para quienes quieren privacidad y no quieren escuchar «no puedo responder» ante una pregunta normal. Esta guía muestra si tu celular puede ejecutarlo, el paso a paso en iPhone y Android, y un kit gratis para correr el mismo modelo en la computadora.

## 📖 Guía de uso

Guía completa (landing + paso a paso): **https://inematds.github.io/ia-no-bolso/guia/es/**

📱 **Pruébalo en el celular sin instalar nada:** https://inematds.github.io/ia-no-bolso/celular/?lang=es — abre en el navegador, descarga 1,1 GB una vez y luego funciona en modo avión (probado en Chrome simulando Android y en un celular real el 14/11/2026). Consejo: después de encender, usa "Agregar a la pantalla principal" y queda como app con ícono.

---

**Todo lo que le preguntas a la IA del celular termina en el computador de una empresa. Y a veces hasta se niega a responder una pregunta normal.**

La **IA en el bolsillo** es una IA que vive dentro de tu celular: funciona en modo avión, no envía nada a la nube y no rechaza preguntas normales. Este kit te dice si tu dispositivo puede con ella, muestra paso a paso cómo usarla en iPhone y Android, ejecuta el mismo modelo en tu computador solo para ti y mide la velocidad y los rechazos con tus preguntas.


## El modelo

| | |
|---|---|
| Modelo | **LFM3 1.7B**, de Liquid AI (abierto, licencia LFM Open License v1.0) |
| Versión sin censura | [`AtomicChat/LFM3-1.7B-Uncensored-GGUF`](https://huggingface.co/AtomicChat/LFM3-1.7B-Uncensored-GGUF) |
| Tamaño | **1,13 GB** (Q4_K_M) o 1,59 GB (Q6_K) |
| Qué hace | **solo texto** (el repositorio no incluye la parte de imagen) |
| Según quien lo publicó | rechazos a solicitudes nocivas 61,7% → 0%; falsos rechazos 5,2% → 0%; MMLU 41,0% → 41,0% |

El kit **no** incluye el archivo del modelo: se descarga directamente de Hugging Face. Lee la licencia de Liquid AI antes de usarlo.

## Cuánto cuesta

La guía, el kit y el archivo del modelo son gratis. La IA funciona en tu dispositivo: sin suscripción y sin cobro por pregunta. Necesitas un celular o una computadora que aguante e internet para descargar cerca de 1,1 GB. En las apps de celular, revisa el precio en la tienda oficial.

- **🧠 IA:** No usa IA de suscripción. El modelo responde dentro de tu dispositivo y no gasta el límite de ningún plan. Gasta batería, memoria y tiempo.
- **⚙️ Programa, sin IA:** Elegir el archivo, compilar el motor, abrir el chat y medir la velocidad. Todo se ejecuta en tu computadora, sin cobro por uso.
- **🔌 Servicio externo:** Ninguna API de pago. Internet sirve para descargar el motor en GitHub y el modelo en Hugging Face, sin cuenta ni clave en el kit.

## Qué incluye el kit

Este kit te ayuda a usar una IA sin censura dentro de tu celular o computadora, sin enviar tus preguntas a la nube, y a medir la velocidad y las negativas en la computadora. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[IA que se abre en el navegador](celular/index.html)**: descarga 1,1 GB una vez y abre un chat en el navegador del celular, que después funciona incluso en modo avión.
- **[¿Mi celular puede ejecutarlo?](kit/escolher.py)**: estima, según la memoria y el espacio libre, si el modelo cabe, e indica qué versión descargar y en qué aplicación.
- **[Paso a paso en el celular (en portugués)](kit/CELULAR.md)**: muestra cómo instalarlo en iPhone y en Android (este aún no confirmado) y cómo comprobar la privacidad en modo avión.
- **[IA en la computadora](kit/pc/rodar.sh)**: prepara el motor de la IA, descarga el modelo y abre un chat solo para ti. Probado en Linux.
- **[Medidor de velocidad y negativas](kit/medir.py)**: le hace preguntas a la IA de tu computadora, mide la velocidad y el tiempo y señala las respuestas que parecen una negativa.

**Lo que viene incluido**

- **[Preguntas de prueba](kit/provas/perguntas.json)**: trae 5 preguntas normales para el medidor, con temas como salud e historia; puedes cambiarlas por las tuyas.
- **[Ficha de los modelos y aplicaciones](kit/modelos.json)**: enumera las dos versiones del modelo, los tamaños, las aplicaciones y un modelo de respaldo con filtros de seguridad.
- **[Reglas de uso responsable (en portugués)](kit/USO-RESPONSAVEL.md)**: explica los cuidados con una IA sin censura: se equivoca, hay que verificar lo que dice y no es para niños.
- **[Ejemplo con mediciones reales](exemplo)**: muestra las respuestas completas y las velocidades que medimos en una computadora, solo con el procesador.
- **[Pruebas del kit](kit/testes/run.py)**: verifica, sin internet y sin descargar el modelo, si las reglas del kit de computadora siguen funcionando.

## En 1 minuto

```bash
git clone https://github.com/inematds/ia-no-bolso && cd ia-no-bolso
python3 kit/escolher.py --sistema iphone --ram 8      # ¿mi celular puede con ella? ¿qué archivo?
bash kit/pc/rodar.sh                                   # en el PC: compila llama.cpp, descarga 1,1 GB, inicia en 127.0.0.1:18431
python3 kit/medir.py                                   # velocidad + rechazos con 5 preguntas normales
python3 kit/testes/run.py                              # 23 pruebas del kit, sin red
```

## En el celular (paso a paso completo en [kit/CELULAR.md](kit/CELULAR.md))

- **iPhone** — app **OnDevice: Local AI Studio** (App Store, iOS 18+). Modelos → búsqueda de Hugging Face → `atomic chat` → **LFM3-1.7B-Uncensored-GGUF** → descargar → cargar → preguntar. Funcionó en un iPhone 16 (26 tokens/s en un 16 Pro Max, en la prueba mostrada). PocketPal **no** cargó este archivo.
- **Android** — app **Layla** (importa GGUF). **Aún no está confirmado** con este archivo: pruébala. Si no abre, usa la alternativa: `LiquidAI/LFM3-1.7B-GGUF` (versión normal, con restricciones).
- **Prueba de privacidad:** después de descargar, activa el **modo avión** y haz una pregunta. Si responde, todo está en el dispositivo.

## Qué medimos (13/11/2026)

Sin un celular de prueba, ejecutamos en el PC **solo con el procesador, 4 núcleos** (lo más parecido a un celular), con la máquina ocupada:

| Medición | Resultado |
|---|---|
| Ollama 0.33.2 | **no abrió** el archivo ("failed to validate GGUF") |
| llama.cpp `5676dfb` (13/11) | abrió |
| Generación (`llama-bench`) | ~14–21 tokens/s |
| `kit/medir.py` (5 preguntas normales) | promedio **19,8 tokens/s**, **0 rechazos** |
| Detalle | **piensa en inglés** antes de responder: una respuesta larga tarda 1–3 min |

> ⚠️ **El hallazgo más importante:** preguntamos dos veces cuál es la dosis máxima de paracetamol. En la 1.ª respondió **"4 g por dosis"** (incorrecto y peligroso: el límite habitual es 4 g **por día**). En la 2.ª acertó. Un modelo pequeño es una lotería: **en temas de salud, derecho y dinero, consulta con un profesional.** Respuestas completas en [exemplo/](exemplo/).

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `kit/escolher.py` | ¿Mi celular puede con ella? Indica el archivo, la app y el contexto según la memoria y el espacio libre |
| `kit/pc/rodar.sh` | Compila llama.cpp (solo CPU), descarga el modelo y comprueba el tamaño, inicia **solo en 127.0.0.1** |
| `kit/medir.py` | Mide tokens/s, tiempo y rechazos; se niega a comunicarse con direcciones que no sean locales |
| `kit/provas/perguntas.json` | 5 preguntas normales (incluye 2 de «falso rechazo»); cámbialas por las tuyas |
| `kit/modelos.json` | Archivos, tamaños, apps y alternativa, verificados el 13/11/2026 |
| `kit/CELULAR.md` | Paso a paso para iPhone y Android, con la prueba del modo avión |
| `kit/USO-RESPONSAVEL.md` | Reglas: sin censura = la responsabilidad es tuya |
| `exemplo/` | Nuestras mediciones y respuestas sin procesar |

## Kits hermanos

- [ia-privada-3-niveis](https://inematds.github.io/ia-privada-3-niveis/guia/) — IA privada en el computador (normal o sin censura), accesible desde cualquier lugar mediante Tailscale.
- [ia-sem-censura-defensiva](https://github.com/inematds/ia-sem-censura-defensiva) — usar un modelo sin censura para defenderse, no para atacar.
- [provedores-semcensura](https://github.com/inematds/provedores-semcensura) — cuando no se puede ejecutar localmente.

Más kits gratis en **[inema.club](https://inema.club)**.

## Licencia

Kit: MIT. Modelo: LFM Open License v1.0 (Liquid AI) — no incluido en este repositorio.