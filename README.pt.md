# TopSky Fonts

Os números das áreas crescem com o zoom.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest) · [Manual em PDF](manual/TopSky-Fonts-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/TopSky-Fonts/total?label=downloads)

![TopSky Fonts](images/topsky-fonts.png)

## Instalar e usar, em resumo

1. Descarrega [`TopSky-Fonts-Quick.exe`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. Muda o zoom do radar: os números das áreas acompanham.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **TopSky Fonts** põe uma letra fina nos números das áreas do TopSky e muda-lhes o tamanho com o zoom: pequenos ao longe, grandes ao perto.

### Para que serve

- Ler os níveis das áreas sem tapar o mapa.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`TopSky-Fonts-Quick.exe`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`TopSky-Fonts-Setup.exe`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`TopSky-Fonts.zip`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`TopSky-Fonts.dll`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts.dll) | Só o plugin. |
| [`Radar-Areas.ttf`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/Radar-Areas.ttf) | A letra dos números das áreas. |
| [`Radar-Sans.ttf`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/Radar-Sans.ttf) | A letra dos números do mapa. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **TopSky-Fonts-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **TopSky Fonts** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **TopSky-Fonts-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **TopSky-Fonts-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **TopSky-Fonts.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.
3. Copia também **Radar-Areas.ttf** para a mesma pasta.
4. Copia também **Radar-Sans.ttf** para a mesma pasta.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **TopSky-Fonts.dll**.
3. Clica em **TopSky Fonts** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **TopSky-Fonts-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **TopSky-Fonts-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **TopSky Fonts**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## No radar

### A mesma área, longe e perto

![A mesma área, longe e perto](images/topsky-fonts-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Ao longe, 10 pontos. |
| **2** | Ao perto, até 34 pontos. |

## Passo a passo

### Usar

1. Abre o EuroScope. Na primeira vez o plugin diz **ready**: fecha e abre outra vez.
2. Muda o zoom do radar: os números acompanham.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Os números não mudam de tamanho. | Os ficheiros **Radar-Areas.ttf** e **Radar-Sans.ttf** têm de estar na mesma pasta do plugin. Fecha e abre o EuroScope duas vezes. |
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/TopSky-Fonts/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh TopSky-Fonts
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
