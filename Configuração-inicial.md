# Configuração inicial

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

    No Windows, pode ser que o Raspberry Pi Zero seja reconhecido como um dispositivo USB Serial, em vez de USB Ethernet; baixe e descompacte o [driver USB Ethernet/RNDIS Gadget](http://www.catalog.update.microsoft.com/ScopedViewInline.aspx?updateid=32589075-1506-4042-9bc4-a3009153023b), abra o Gerenciador de Dispositivos e atualize o driver para que o Pi Zero seja reconhecido corretamente.