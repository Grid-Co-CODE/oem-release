# oem-release — canal de atualização do OS Creator

Este repositório **não tem código**. Ele existe só para hospedar os instaladores que o
aplicativo **Criar OS - Fracttal** baixa sozinho quando há versão nova. O código vive em
[`Grid-Co-CODE/oem`](https://github.com/Grid-Co-CODE/oem).

## Como funciona

A cada release publicada aqui vão dois arquivos:

| arquivo | para quê |
|---|---|
| `CriarOS-Fracttal-Setup.exe` | o instalador |
| `versao.json` | o número da versão, o link do instalador e a lista de novidades |

Ao abrir, o app lê o `versao.json` da release mais recente. Se o número for maior que o dele,
oferece a atualização, baixa o `.exe` e instala. O endereço fica **gravado dentro do executável
de cada pessoa** — por isso trocá-lo exige publicar antes aqui e só depois mudar o app, nessa
ordem. Errar a ordem significa reinstalar máquina a máquina: não há comando remoto.

## Por que é público

Repositório privado exigiria uma credencial do GitHub dentro do aplicativo para o download
funcionar — um segredo distribuído em todas as máquinas, que é o que se quer evitar. Como aqui
só há instalador, o repositório é público e **nenhum segredo entra no `.exe` publicado**.

O instalador que a equipe usa é distribuído pelo SharePoint e é o único que carrega a credencial
de escrita do banco. O `.exe` deste repositório serve à atualização automática e não a contém.

## Quem publica

O `release.py` da máquina de build faz tudo numa tacada: sobe a versão, compila, gera o
instalador, copia para o SharePoint e publica a release aqui.
