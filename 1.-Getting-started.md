Bem vindo a wiki do vsss_python!

## Dependencias
- Ubuntu (Ultima versão se possivel)
- Git [Como instalar Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- Docker Engine - [Como instalar Docker](https://docs.docker.com/engine/install/ubuntu/)

## Ambiente Docker

O simulador é antigo e foi desenvolvido para versões anteriores do Ubuntu, além de depender de diversas dependências para funcionar. Para contornar esses problemas, vamos utilizar um *container* do Docker. Ele funciona como uma máquina virtual e garante o mesmo ambiente em diferentes computadores.

### Instalação do Simulador
[fbot-furg/vsss\_docker](https://github.com/fbot-furg/vsss_docker)

Vamos iniciar criando uma pasta que será nosso *workspace* para o vsss, chamada `vsss_ws`, e salvá-la no diretório *home*  `~/`.  do Ubuntu.

-   Abra o terminal no seu computador, ou pressione as teclas Ctrl+Alt+T no teclado.
-   No terminal, digite o seguinte comando e pressione Enter:
```bash
cd ~/ 
mkdir vsss_ws
```
 - Entre na pasta criada:
```bash
cd vsss_ws
```
 - Clone o nosso repositório com os arquivos do Docker: [fbot-furg/vsss\_docker](https://github.com/fbot-furg/vsss_docker)
```bash
git clone https://github.com/fbot-furg/vsss_docker.git
```
 - Entre no repositorio clonado
```bash
cd vsss_docker
```

#### Buildando e Executando Imagens do Docker

Agora é necessário construir as imagens do Docker. Essa etapa é feita apenas uma vez, uma vez que temos as imagens *buildadas*. Só precisamos executar os *containers*. Essa etapa só precisa ser repetida se houver alguma alteração nos arquivos `Dockerfile` ou `constants.json`. 

Temos dois arquivos de *build*: 
`build.sh` onde é feita e instalação do [SSL-VISION](https://github.com/RoboCup-SSL/ssl-vision) e [VSSReferee](https://github.com/VSSSLeague/VSSReferee).
`buildFira.sh` onde é feita e instalação do [FiraSim](https://github.com/VSSSLeague/FIRASim) e [VSSReferee](https://github.com/VSSSLeague/VSSReferee).

**Para esse tutorial, apenas o [FiraSim](https://github.com/VSSSLeague/FIRASim) e [VSSReferee](https://github.com/VSSSLeague/VSSReferee) são necessários**

 - Para *buildar* a imagem, digite o seguinte comando (lembrando que precisamos *buildar* a imagem apenas uma vez):
```bash
sudo sh buildFira.sh
```
 - Agora execute o *container* e o simulador será aberto:
```bash
sudo sh runFira.sh
```


## Enviando Comandos para o simulador
#todo adicionar links para protobuf e multicast
Comunicação é feita usando *protobuf* e *multicast*, mas não é necessário pq ja temos uma api em pyhton para lidarmos com isso `Comunication.py`, e uma em rust

vamos continuar esse tutorial em python

 - Abra um novo terminal e entre no `vsss_ws`
```bash
cd ~/vsss_ws
```
 - Clone nosso repositorio e abra a pasta com sua IDE de escolha.
```bash
git clone https://github.com/fbot-furg/vsss_python.git

#Visual Studio Code
code vsss_python
```

crie um arquivo chamado `main.py` dentro da pasta `/src`. E escreva o seguinte código:

#todo comando para fazer o robo amarelo de id 0 girar
```python
#code
```
#todo adicionar descrição do que cada linha de comando faz

Outros exemplos podem ser encontrados na pasta `/examples`

