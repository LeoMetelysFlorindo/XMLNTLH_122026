



06/12/2026 13:50h
------------------

POR MANOEL LEONARDO METELIS FLORINDO


- CONVERSÃO DO PDF DA BIBLIA SAGRADA NVT PARA XML 
- PADRONIZAÇÃO PARA INSERÇÃO NO PROJETO WEB BIBLIA ON-LINE 
CRIADO NESTA MESMA DATA

- FEITO COM O APLICATIVO DO CODEX

- TEMPO DE TRABALHO

1 hora e 25 minutos de tempo decorrido ontem, 5/12 — das 13h50 às 15h15 (horário de Manaus).

==============================================================================================


# Conversão da Bíblia NTLH de PDF para XML

## Objetivo

Extrair o texto bíblico da edição NTLH fornecida em PDF e convertê-lo para XML, usando como referência de estrutura o arquivo `nvi_mlmf.xml` da mesma pasta.

## Arquivos

- **PDF de origem:** `Biblia Sagrada NTLH - Nova Trad - Sociedade Biblica do Brasil.pdf`
- **XML de referência:** `nvi_mlmf.xml`
- **XML gerado:** `ntlh_mlmf.xml`

## Escopo da extração

Foi incluído somente o conteúdo bíblico, de Gênesis a Apocalipse. Capa, índice, introduções, títulos editoriais de seção, notas de estudo e materiais posteriores ao texto bíblico foram excluídos.

## Formato

O XML usa UTF-8 e segue a estrutura da referência NVI: elemento raiz `<bible>`, livros em `<book>`, capítulos em `<c>` e versículos em `<v>`. Os atributos `name`, `abbrev` e `chapters` dos livros seguem o XML de referência; capítulos e versículos são identificados pelo atributo `n`.

Quando a edição NTLH apresenta um único texto para uma faixa de versículos (por exemplo, `9-10`), a faixa é preservada no atributo `n` de um único elemento `<v>`. Isso mantém o texto sem duplicá-lo.

## Validação

- XML bem-formado e reaberto após a gravação.
- 66 livros e 1.189 capítulos, com metadados e estrutura de livros/capítulos correspondentes ao XML de referência.
- 30.308 elementos de versículo, incluindo 297 elementos com numeração em faixa; as faixas representam 31.101 referências de versículos.
- Nenhum elemento de versículo vazio.
- Primeiro texto: Gênesis 1:1. Último texto: Apocalipse 22:21.
- Conferência de conteúdo em Gênesis 6:8 após a remoção dos títulos editoriais.

A numeração da edição NTLH difere da NVI em três finais de capítulo: 1 Samuel 20 (42 versículos na NTLH; 43 na NVI), João 7 (52; 53) e 2 Coríntios 13 (13; 14). A numeração da NTLH foi mantida conforme a fonte.

## Tempo de trabalho

A conversão levou **38 minutos e 49 segundos de tempo decorrido**, conforme o intervalo de início e conclusão registrado na conversa. Esse valor representa o tempo da atividade, não o consumo ou saldo de uso da conta Codex.
