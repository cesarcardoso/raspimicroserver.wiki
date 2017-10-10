# Antes de instalar

## Hardware

É necessário um Raspberry Pi Zero ou Zero W; o Zero W tem a vantagem de [ter oficialmente no Brasil](https://www.filipeflop.com/blog/chegou-a-raspberry-pi-zero-w/).

Compre um cartão SD, da maior capacidade que puder comprar; não teremos como utilizar um disco externo, já que usaremos a porta USB OTG para a conexão junto ao computador.

Também tenha à mão um cabo USB para microUSB normal.

## Configuração de sistemas operacionais

### Zeroconf e Windows

Usaremos Zeroconf/Bonjour, e o Windows não tem suporte nativo a esta tecnologia; caso sua máquina Windows não tenha o iTunes instalado, instale o [Bonjour Print Services](https://support.apple.com/kb/DL999), que funciona em todas as versões.

> O WSL/Bash on Ubuntu on Windows não consegue resolver nomes Zeroconf/Bonjour; este problema não ocorre com o [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), o [Git for Windows](https://git-for-windows.github.io/) e o [OpenSSH for Windows](http://www.mls-software.com/opensshd.html).

### Etcher or not Etcher

O surgimento do [Etcher](https://etcher.io/) facilitou muito o trabalho de gravar imagens SD e USB, não apenas para quem usa Windows, mas também para quem, mesmo em MacOS ou Linux, sempre se enrola com o `dd`. É altamente recomendado instalar, principalmente se você não pretende parar nas suas experimentações com Raspberry Pi ou outros SBCs.

*_Siga para a [Configuração Inicial](https://github.com/cesarcardoso/raspimicroserver/wiki/Configura%C3%A7%C3%A3o-inicial)_*