# Instrumenta-o-e-Micro-carrinho-controle-remoto
Projeto desenvolvido para a disciplina ECA409 e ECA407.

Instituição: Instituto Mauá de Tecnologia.

## Descrição:
Este projeto consiste em um sistema de um carrinho que deve se mover baseado em um controle remoto ou na utilização de uma inteligência artificial que através de uma câmera consegue visualizar as faixas de uma pista projetada.  

## Objetivo
Desenvolver um carro capaz de seguir o caminho de uma pista autonomamente e ser manipulado através de um controle remoto, adicionalmente deve receber informações através de sensores para evitar colisões e leitura de consumo/carga da bateria.

## Funcionamento
O sistema opera conforme o fluxo abaixo:
Opção 1:
```
Câmera
    │
    ▼
Raspberry pi Pico 3
    │
    ▼
Inteligência Artificial
    │
    ▼
Sensor de proximidade (verifica colisão)
    │
    ▼
Resposta do sistema nos motores das rodas

```
Opção 2:
```
Câmera
    │
    ▼
Raspberry pi Pico 3
    │
    ▼
Controle Remoto
    │
    ▼
Sensor de proximidade (verifica colisão)
    │
    ▼
Resposta do sistema nos motores das rodas

```

## Lista de materiais

<img width="211" height="204" alt="image" src="https://github.com/user-attachments/assets/ed0c228e-058a-49b1-8816-8157d1fce5a7" />


Componentes Utilizados
Computador
Raspberry Pi Pico
Módulo Laser
LED (utilizado como fotodetector)
Circuito amplificador (transmissor)
Circuito amplificador (receptor)
Alto-falante
Resistores
Capacitores
Protoboard
Cabos de conexão
Fonte de alimentação
Princípio de Funcionamento
O computador reproduz uma música.
O sinal de áudio é amplificado.
O laser recebe esse sinal e varia sua intensidade luminosa.
O LED receptor detecta as variações de luz.
O LED gera um pequeno sinal elétrico correspondente ao áudio.
O sinal é amplificado.
O Raspberry Pi Pico recebe o sinal e realiza sua modulação.
O Sinal passa por um filtro passa-baixas.
O Sinal se torna som.
Resultados
O sistema foi capaz de transmitir o sinal de áudio por comunicação óptica. A utilização do LED como receptor permitiu recuperar as informações enviadas pelo laser, sendo necessária uma etapa adicional de amplificação antes do processamento pelo Raspberry Pi Pico.

Possíveis Melhorias
Utilização de fotodiodo em substituição ao LED receptor.
Controle automático de ganho.
Maior alcance da transmissão.
image
Link para a apresentação
https://mauabr-my.sharepoint.com/:p:/r/personal/23_01209-9_maua_br/Documents/Documentos/Laser%20ppt.pptx?d=w85950283ec514298a94fb7b454f34cc0&csf=1&web=1&e=jyBJ3P

Autores
Pethros Tsiloufas 21.01351-9

Giovanni Corradini Nunes 23.00909-8

Giovanna Macarroni Freire 23.00991-8

Thomas Schneider Mourão 23.01209-9
