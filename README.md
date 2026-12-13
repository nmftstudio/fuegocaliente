# Fuego — pasá la llama

Webapp de un solo archivo (index.html). Dos celulares, una llama.

## Cómo se juega
1. Uno toca "Crear sala" y le pasa el código de 4 letras al otro. El otro toca "Unirme".
2. Quien tiene la llama la tira con un movimiento fuerte del celular (o deslizando hacia arriba en la pantalla).
3. Quien la recibe tiene una ventana corta para atajarla (sacudir o tocar). Cada pasada la hace más grande y rápida, y la ventana se achica. Desde la 5ª pasada la llama es azul.
4. La mecha es secreta: explota en manos de quien la tenga. El que se quema pierde.

## Publicarla
Subí index.html a cualquier hosting con HTTPS (GitHub Pages, nmft.ar, etc.). Los sensores de movimiento y la cámara no funcionan sin HTTPS.

## Notas técnicas
- WebRTC (DataChannel) vía PeerJS 1.5.4; el signaling usa el broker público gratuito de PeerJS. Para producción conviene uno propio (peerjs-server) y un TURN propio: en redes móviles con CGNAT puede no conectar solo con STUN.
- iOS pide permiso de movimiento: se pide al tocar "Crear sala" / "Unirme".
- Vibración: solo Android (iOS Safari no la soporta).
- En PC se prueba con el mouse: deslizar hacia arriba tira, un click ataja.
