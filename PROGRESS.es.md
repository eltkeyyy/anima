# Registro de progreso

[English](PROGRESS.md) · [Deutsch](PROGRESS.de.md) · **Español** · [Français](PROGRESS.fr.md) · [Русский](PROGRESS.ru.md) · [Volver al README](README.es.md)

Esta página muestra en qué se trabaja ahora, qué problemas surgieron durante el desarrollo y cómo se resolvieron. Las entradas llevan fecha y, cuando es posible, mediciones. Estados: *resuelto*, *en curso*, *abierto*.

Última actualización: 8 de diciembre de 2026

## En curso

| Tema | Estado |
| --- | --- |
| Pausas de varios segundos de la tarjeta gráfica en la conversación | causa encontrada, corrección en construcción (ver abajo) |
| Prueba global de los nuevos componentes inspirados en el cerebro (vía rápida de reflejos, mantener el papel estable, emociones mezcladas, dirección de carácter sin componentes emocionales) | construidos, prueba global en marcha |
| Prueba del nuevo motor de inferencia en conversación real | pendiente |
| Medición de las nuevas direcciones emocionales (impulso, vínculo con el usuario, cansancio) | preparada |
| Modo de sueño: prueba en conversación real (dormirse por la noche, despertar desde el sueño profundo) | construido, aún sin probar |
| Mensajes de voz con un micrófono real | pendiente |

## Problemas y soluciones

| Fecha | Problema | Solución | Resultado | Estado |
| --- | --- | --- | --- | --- |
| 8 dic 2026 | Velocidad de generación limitada por el motor de inferencia | Cambio de llama.cpp al motor de inferencia [Strata](https://github.com/Niko1221/Strata), compilado para esta tarjeta gráfica (AMD RX 6700 XT) y ampliado para que la dirección emocional pueda fijarse en cada petición; predicción de varios tokens activada | 69 a 70 tokens/s en lugar de 38,1 (1,8 veces más rápido), mismo modelo y mismas preguntas; primer token en la vía real del chat 0,2 a 0,9 s | resuelto |
| 8 dic 2026 | Pausas de 6 a más de 60 s antes de una respuesta. Medido con el contador del propio controlador: el controlador gráfico detiene la tarjeta mientras Linux compacta o intercambia memoria que la tarjeta comparte | Previsto en Anima: menos espacios de aparcamiento, y fijos, para contextos apartados; al cambiar, reutilizar bloques de memoria existentes en lugar de pedir memoria nueva; omitir el aparcamiento si queda poca memoria. Un búfer mayor en la memoria gráfica se midió y no ayuda | antes: 32 a 64 s de detención por prueba; después: pendiente | en curso |
| 8 dic 2026 | La dirección de carácter contenía también componentes emocionales y empujaba el estado de ánimo en una dirección | Componentes emocionales eliminados por cálculo de la dirección de carácter | se conserva el 78 % del componente de estilo; las emociones actúan solo por sus propias direcciones | resuelto |
| 8 dic 2026 | Se probó un nuevo archivo de datos para la predicción de varios tokens, publicado el 7 dic | Medido con el modelo en uso; se mantiene el archivo anterior | aceptación del 56 % con el nuevo frente al 65 a 69 % con el anterior | resuelto |
| 8 dic 2026 | Tiempo de espera antes del trabajo en segundo plano: tras una pausa Anima respondía más despacio que mientras estaba ocupada | Sin espera tras una respuesta; el trabajo en segundo plano empieza enseguida y un mensaje nuevo lo interrumpe. El mensaje se lee ya mientras el usuario escribe | lectura al enviar 0,1 s | resuelto |
| 8 dic 2026 | Fallo de la salida de ayuda del motor de inferencia (valor nulo en el texto de ayuda) | Solo ocurre al mostrar la ayuda, no en funcionamiento; documentado | | abierto, sin efecto en el funcionamiento |
| 8 dic 2026 | Fallo del programa principal al apagarse: un hilo seguía calculando después de liberar el modelo | Causa identificada | | abierto |
| 7 dic 2026 | Una actualización del controlador gráfico (Mesa) dejó sin funcionar la vía Vulkan: la GPU ya no se encontraba porque se cargaba antes una biblioteca del sistema más antigua | El programa carga ahora la biblioteca correcta antes que todo lo demás | la GPU vuelve a encontrarse, sin más fallos | resuelto |
| 7 dic 2026 | Sin sueño real: la necesidad de descanso era una fórmula, no una consecuencia de lo ocurrido durante el día | Modo de sueño construido en tres etapas: una cola de experiencias sin procesar que crece durante el día y se trabaja de verdad en el sueño (ordenar, condensar, comparar, atenuar emociones fuertes, desvanecer); ciclos de sueño con fases; los sueños se guardan con su origen, nunca como hechos | calibrado con datos reales: 74 % a las 21 h, 91 % a las 23 h, 100 % a medianoche | resuelto; prueba en conversación real pendiente |
| 7 dic 2026 | Al construir el modo de sueño se hallaron dos fallos antiguos: la necesidad de descanso había dejado de contarse en la vía rápida desde el 2 dic y la carga diaria estaba atascada en "dormida" desde el 1 dic | Ambos corregidos | los valores vuelven a moverse | resuelto |
| 6 dic 2026 | La memoria no llegaba a las respuestas: herramienta de memoria usada en 4 de 51 respuestas, actividades del tiempo libre desconocidas en la conversación, fechas perdidas ("ayer") | Registro de acciones escrito por el programa, verificador de afirmaciones, hora en cada mensaje, búsqueda por significado, libro de reglas permanente, resumen al apagar | 29 de 29 pruebas automáticas | resuelto; prueba en conversación real pendiente |
| 6 dic 2026 | Primera prueba de la autocorrección: Anima se respondía a sí misma, tres seguimientos para una respuesta, nombres de campos internos visibles | Como máximo un seguimiento por respuesta; ninguno si el asunto ya se aclaró en la conversación; campos recortados limpiamente | sin repeticiones en pruebas posteriores | resuelto |
| 4 dic 2026 | El primer token en la conversación tardaba 41 a 45 s, con picos de hasta 51 s. Las respuestas con emoción se releían sin emoción y la recuperación de recuerdos bloqueaba la respuesta | Estado emocional conservado al releer, recuperación solo tras un periodo de calma, conversación mantenida en su sitio durante la lectura previa | mediana 1,1 s (6 dic, 34 respuestas) | resuelto |
| 4 dic 2026 | Bloqueo al arrancar: apagar poco antes de un arranque dejaba el programa esperando sin fin | El arranque espera a que termine el apagado y muestra el paso actual y el motivo de una interrupción | | resuelto |
| 4 dic 2026 | Con emoción fuerte aparecía literalmente en la respuesta una marca interna de pensamiento | Marca bloqueada en la salida | | resuelto |
| 4 dic 2026 | Volver del tiempo libre a la conversación tardaba 21 s | Contextos separados para la conversación y el trabajo en segundo plano | 1,8 s | resuelto |
| 3 dic 2026 | llama.cpp ignoraba los vectores de dirección en la arquitectura Qwen 4 | Soporte añadido a llama.cpp | integrado como [pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786) el 5 dic | resuelto |
| 3 dic 2026 | Partes del modelo fijadas en memoria principal eran desplazadas al intercambio comprimido por pruebas; el sistema se bloqueaba | Fijación solo dentro de un área de memoria excluida del intercambio | sin más bloqueos de este tipo | resuelto |
| 2 a 3 dic 2026 | El modelo no cabe en la memoria gráfica; había que leer partes del modelo desde el SSD (6,5 a 8,2 tokens/s) | Las partes más usadas se mantienen en memoria principal y se cargan por adelantado mientras el usuario escribe | primer token 0,6 s; 8,6 tokens/s; estas partes cubren el 98 % de los usos de expertos | resuelto, sustituido después por Qwen 4 |

## Límites conocidos de la configuración actual

- Con el nuevo motor de inferencia aún no están disponibles la entrada de imágenes ni los pequeños pesos adicionales del modelo; para ello el motor anterior sigue disponible mediante un selector.
- La detección de errores en el chat que activa la autocorrección aún no está calibrada con conversaciones reales.
