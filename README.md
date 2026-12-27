# Tá na Mão

Base de conhecimento de procedimentos de atendimento, em PWA de página
única: busca rápida (sem acento, vários termos), categorias, rascunho por
item, lixeira com desfazer e alterações guardadas no aparelho. A base
central é **cifrada** (`procedimentos.enc`, AES-256-GCM) e só abre com o
arquivo-chave da equipe importado no aparelho — o conteúdo não fica
público no repositório.

## Instalar

Abra o endereço do app no Chrome do Android e use **Instalar aplicativo**
ou **Adicionar à tela inicial** (menu ⋮). No iPhone, abra no Safari,
Compartilhar → **Adicionar à Tela de Início**. Depois da primeira abertura
com a chave importada, o app funciona offline: a base decifrada e as
alterações ficam guardadas no aparelho (IndexedDB).

## Chave da equipe

- `chave-equipe.json` neste repositório é o **registro público** da chave
  (nome, versão e a parte remota). Ele é público por desenho e sozinho
  não abre nada.
- O **arquivo-chave** da equipe e o **backup do segredo** de geração
  **nunca** entram neste repositório, em chat nem em lugar público. Quem
  gera e guarda é o mantenedor, no aparelho dele.
- Sem o arquivo-chave importado (Base e chave → Importar arquivo-chave),
  a central cifrada não abre. Chave errada é recusada e a anterior é
  mantida; registro revogado bloqueia central nova sem apagar a cópia já
  guardada no aparelho.

## A primeira central

Este pacote nasce **sem `procedimentos.enc`** de propósito: a primeira
central é gerada pelo mantenedor, não vem pronta do repositório.

1. Publicar este pacote (app + registro) no GitHub Pages.
2. No aparelho do mantenedor, abrir o app, importar o arquivo-chave
   oficial. Como ainda não há central publicada para conferir, o app
   guarda a chave marcada **não conferida** — conferir nome e versão.
3. Importar a base antiga (`procedimentos.js`) em Base e chave →
   Importar, conferindo a prévia.
4. Exportar a central cifrada (Base e chave → Exportar). O app pede
   confirmação nomeando a chave, cifra, autoverifica decifrando e entrega
   o `procedimentos.enc` (compartilhar sai como `.txt`; baixar mantém o
   nome).
5. Publicar esse `procedimentos.enc` neste repositório. Daí em diante,
   quem tem a chave baixa e abre a central; alterações locais continuam
   no aparelho e são curadas pelo mantenedor antes de virarem a versão
   seguinte da central.

## Checklist de publicação

- [ ] Repositório `ta-na-mao` criado pelo mantenedor.
- [ ] Ok explícito do mantenedor para esta publicação.
- [ ] Conferir que só vão: `index.html`, `manifest.webmanifest`,
      `service-worker.js`, `icons/icon.svg`, `chave-equipe.json` e este
      README (o `procedimentos.enc` entra depois, pelo fluxo acima).
- [ ] Conferir que arquivo-chave e backup do segredo **não** estão no
      pacote.
- [ ] Pages ativado; abrir o endereço, conferir rodapé “Tá na Mão · v1”,
      aviso honesto de primeira central ainda não publicada e importação
      da chave.
- [ ] Depois de publicar a primeira central: reabrir o app e conferir
      central v1 aberta e chave conferida.

## Versões

App v1 (cache `ta-na-mao-v1`). Ao publicar uma versão nova do app, subir
o número no rodapé (`APP_VERSAO`) e no cache do service worker juntos.
