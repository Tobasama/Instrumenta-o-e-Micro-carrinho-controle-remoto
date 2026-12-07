# Instrumentação-e-Micro-carrinho-controle-remoto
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




## Principio de funcionamento 

Captura de imagem: a câmera frontal registra imagens da pista em tempo real.

Processamento de imagem: a inteligência artificial analisa as imagens e identifica as bordas da pista.

Identificação da trajetória: o algoritmo calcula a posição do veículo em relação ao centro do percurso.

Tomada de decisão: a IA determina se o veículo deve virar para a direita, esquerda ou continuar em linha reta.

Execução dos comandos: o microcontrolador recebe as instruções e controla os motores e a direção do carrinho.

Realimentação: a câmera captura novas imagens, permitindo que o sistema atualize suas decisões continuamente.

## Possíveis Melhorias

Aplicação da camera em lugares mais escuros.

aceleração e desaceleração do carrinho.

## PCB Principal

<img width="1098" height="726" alt="WhatsApp Image 2026-12-06 at 23 54 08 (1)" src="https://github.com/user-attachments/assets/3578c2b5-aff0-4b74-b423-dd44a54bfe3c" />


<img width="833" height="732" alt="WhatsApp Image 2026-12-06 at 23 54 08" src="https://github.com/user-attachments/assets/ded5ed2b-0abf-4456-881e-52bb6c5ec7fa" />

## PCB sensor de proximidade
<img width="1035" height="347" alt="WhatsApp Image 2026-12-06 at 23 54 08 (2)" src="https://github.com/user-attachments/assets/53cb170f-4d00-43a0-9825-8efef14f7d10" />


## Pista

<img width="760" height="471" alt="WhatsApp Image 2026-12-06 at 23 54 51" src="https://github.com/user-attachments/assets/395b9b5d-2f2b-4485-9243-4b8a991ac522" />

<img width="339" height="615" alt="WhatsApp Image 2026-12-06 at 23 54 51 (1)" src="https://github.com/user-attachments/assets/a4452c37-249b-48c8-adba-670ed6f2e1e0" />

## Diagramas

<img width="778" height="252" alt="image" src="https://github.com/user-attachments/assets/b2b4183e-5afa-43d7-a02a-70c40be85944" />

<img width="773" height="427" alt="image" src="https://github.com/user-attachments/assets/f5e2f5e6-7dce-471e-8b92-9c9c7f4f9dfa" />

<img width="793" height="326" alt="image" src="https://github.com/user-attachments/assets/152304e9-8eee-44f2-bf8f-3f540024d60c" />

## Link para a apresentação

https://mauabr-my.sharepoint.com/:p:/g/personal/21_01351-9_maua_br/IQBjowe2ftzrQqFuxUelbtFuAVd_w1NPP0l-oJrdQ2twkNY?rtime=hqtRBeRP30g

## Protótipo
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-06 at 23 54 42" src="https://github.com/user-attachments/assets/5e65f150-81db-4f3a-a1b9-f05d9efaab93" />


Autores
Pethros Tsiloufas 21.01351-9

Giovanni Corradini Nunes 23.00909-8

Giovanna Macarroni Freire 23.00991-8

Thomas Schneider Mourão 23.01209-9
