# Configuração inicial

## Sistema operacional

Baixe o Raspbian (aconselho o Stretch Lite, que é menor) [na Raspberry Pi Foundation](https://www.raspberrypi.org/downloads/raspbian/); siga as [instruções de instalação](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) (em inglês) para passar a imagem para o microSD.

Retire o microSD do seu computador.

## Antes de plugar no Raspi

Recoloque o microSD no seu computador. Serão montadas duas partições: a partição de boot e a partição de dados (esta última não será acessível a partir do Windows).

Mude para o diretório-raiz da partição de boot e:
- edite o arquivo `config.txt` adicionando `dtoverlay=dwc2` ao final.
- crie um arquivo chamado `ssh` (sem extensão) para permitir o acesso SSH.
- edite o arquivo `cmdline.txt` adicionando `modules-load=dwc2,g_ether` depois de `rootwait`.
    - em dúvida? veja [aqui](https://pastebin.com/WygSaptQ) como o `cmdline.txt` fica.

Retire o microSD do seu computador. Coloque no Raspi.