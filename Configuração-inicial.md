# Configuração inicial

_*Esta página tem como base este gist de Andrew Mulholland: https://gist.github.com/gbaman/975e2db164b3ca2b51ae11e45e8fd40a*_

## Sistema operacional

Baixe o Raspbian (aconselho o Stretch Lite, que é menor) [na Raspberry Pi Foundation](https://www.raspberrypi.org/downloads/raspbian/); siga as [instruções de instalação](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) (em inglês) para passar a imagem para o microSD.

Retire o microSD do seu computador.

Recoloque o microSD no seu computador. Serão montadas duas partições: a partição de boot e a partição de dados (em Windows, apenas a partição de boot será montada).

Mude para o diretório-raiz da partição de boot e:
- edite o arquivo `config.txt` adicionando `dtoverlay=dwc2` ao final.
- crie um arquivo chamado `ssh` (sem extensão) para permitir o acesso SSH.
- edite o arquivo `cmdline.txt` adicionando `modules-load=dwc2,g_ether` depois de `rootwait`.
    - em dúvida? veja [aqui](https://pastebin.com/WygSaptQ) como o `cmdline.txt` fica.

Retire o microSD do seu computador.

## Plugando o Raspi no computador

Coloque o microSD preparado no Raspi. Plugue a ponta microUSB do cabo na porta USB OTG e a porta USB no seu computador. Espere 90 segundos no primeiro boot, 15 a 30 segundos nos boots subsequentes, para que o Raspi boote e esteja disponível em `raspberrypi.local`.

> No Windows, pode ser que o Raspberry Pi Zero seja reconhecido como um dispositivo USB Serial, em vez de USB Ethernet; baixe e descompacte o [driver USB Ethernet/RNDIS Gadget](http://www.catalog.update.microsoft.com/ScopedViewInline.aspx?updateid=32589075-1506-4042-9bc4-a3009153023b), abra o Gerenciador de Dispositivos e atualize o driver para que o Pi Zero seja reconhecido corretamente.

## Primeira configuração do Raspi Zero

Assim que estiver disponível por SSH, se conecte a raspberrypi.local com usuário *pi* e senha raspberry (o padrão do Raspbian); ao logar, execute `sudo raspi-config` e mude pelo menos a senha do usuário *pi*, GPU Memory para 16 e Localisation Options para pt_BR; se você instalou o Raspbian "full", mude o boot para CLI; se você quiser, mude o hostname.

É a hora de compartilhar a sua conexão Internet com o Raspi, já que precisaremos dela para instalar pacotes; tem umas dicas [aqui](https://learn.adafruit.com/turning-your-raspberry-pi-zero-into-a-usb-gadget/ethernet-tweaks#sharing-network-access-to-your-pi).

Com a conexão compartilhada, aproveite para atualizar sua instalação (e testar se está tudo funcionando!):

```
sudo apt-get update && sudo apt-get upgrade
```

Reinicie o Raspi.

_*Siga para a [Instalação do Nextcloud](https://github.com/cesarcardoso/raspimicroserver/wiki/Instala%C3%A7%C3%A3o-do-Nextcloud)*_