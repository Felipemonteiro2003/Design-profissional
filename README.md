# Frigate - NVR com detecção de objetos em tempo real para câmeras IP
Um NVR completo e local projetado para o Home Assistant com detecção de objetos por IA. Utiliza OpenCV e Tensorflow para realizar a detecção local de objetos em tempo real para câmeras IP.

O uso de uma GPU ou acelerador de IA, como Google Coral ou Hailo, é altamente recomendado. Aceleradores de IA superam até mesmo as melhores CPUs com pouquíssima sobrecarga.

Integração estreita com o Home Assistant por meio de um componente personalizado
Projetado para minimizar o uso de recursos e maximizar o desempenho, procurando objetos apenas quando e onde for necessário
Aproveita bastante o multiprocessamento com ênfase no processamento em tempo real de cada quadro
Usa uma detecção de movimento de sobrecarga muito baixa para determinar onde executar a detecção de objetos
A detecção de objetos com TensorFlow é executada em processos separados para FPS máximo
Comunica-se via MQTT para fácil integração com outros sistemas
Grava vídeos com configurações de retenção baseadas em objetos detectados
Gravação 24 horas por dia, 7 dias por semana
Retransmissão via RTSP para reduzir o número de conexões com sua câmera
Suporte WebRTC e MSE para visualização ao vivo de baixa latência

#Documentação

Veja a documentação em https://docs.frigate.video
