Quito, 16 de agosto de 2020

El objetivo de este proyecto es: transmitir video o una secuencia de imágenes desde un cliente(Browser: PC, Smartphone) hacia un receptor (Browser: PC, Smartphone) en tiempo real. Para conseguirlo se ha utilizado un servidor websocket Node.js quien se encarga de intermediario entre múltiples clientes y receptores. En el lado del cliente (camara y monitor) se ha utilizado WebRTC para acceder a la cámara y micrófono del dispositivo ademas de las etiquetas <video> y <canvas> de HTML5 para mostrar el stream. Por otra parte se utiliza websockets (dos versiones wss y ws por pruebas) para enviar imágenes hacia el servidor websocket cada cierto intervalo de tiempo. El servidor websocket implementado sobre Node.js suple el servidor STUN que especifica el estándar WebRTC. Finalmente, las imágenes son enviadas utilizando un identificador para que al momento de llegar al monitor puedan ser renderizadas según sea al cliente que las envió.

Conclusiones:
Se logró transmitir satisfactoriamente imágenes desde el navegador (Pc: Chrome, Firefox, Edge y Android: Chrome) utilizando varios clientes (cámara) y varios (monitor). Funciona correctamente utilizando un certificado auto-firmado para Https y sobre Http y respectivamentes sobre Wss y Ws. Finalmente, para obtener una aplicación web que funcione sobre varios tipos de S.O y navegadores respectivamente sería una buena alternativa explorar el funcionamiento utilizando frameworks para desarrollo de aplicaciones híbridas (React Native, Ionic, Angular etc...) y nativas.

Los inconvenientes encontrados son:
-No se puede manipular el stream entregado por el navegador
-Al momento de obtener una captura (<video>) y asignarla a un <canvas> se pierde calidad de imagen muy pequeña ya que el navegador al comprimir la imagen genera perdidas
-Es necesario implementar Https para que sea posible negociar el protocolo sobre Wss
-Safary de Iphone no permite usar un certificado auto firmado para desarrollo a diferencia de Android y navegadores de PC
-Safary de Iphone no implementa correctamente Wss y ocurre un error desconocido que no fue posible resolver en el tiempo asignado

Autor: ivan.velasco.dev@gmail.com

