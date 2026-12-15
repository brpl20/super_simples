# Publicação diária: cron do Pages em quatro rodadas

## Pedido

Bruno: há um caminho para os artigos serem publicados dia a dia. Conferir se
está certo; se não estiver, agendar para que rode corretamente e os artigos
saiam no dia certo.

## Como o post de data futura entra no ar

- `_config.yml`: `future: false` e `timezone: America/Sao_Paulo`. O Jekyll só
  inclui o post quando a data dele já chegou no horário de Brasília.
- `.github/workflows/pages.yml`: build e deploy no push para `main` e por
  `schedule`. Sem rebuild no dia, o post não sobe.

## O que estava errado

O schedule era `'0 9 * * *'` (06:00 em Brasília), uma rodada por dia. As
rodadas reais em dezembro/2026 (gh run list) saíram entre 17:42 e 06:17 UTC do
dia seguinte. Em horário de Brasília:

- 09/12 às 20:56: o post de 09/12 só entrou no ar à noite.
- 14/12: nenhuma rodada no dia. Post datado de 14/12 teria ficado para 15/12.

## Decisão

- Quatro rodadas por dia, minuto 17: `'17 3,9,15,21 * * *'` (00:17, 06:17,
  12:17 e 18:17 em Brasília). Minuto quebrado sofre menos atraso que o minuto
  cheio; a rodada logo depois da meia-noite publica o post do dia e as outras
  cobrem atraso ou rodada perdida.
- Repositório público: Actions sem custo de minutos. O build é idempotente.
- Fora do escopo: os arquivos de um repositório git bare versionados na raiz
  (`config`, `HEAD`, `description`, `hooks/`, `info/`) que o Jekyll publica.
  Não têm segredo (`config` só tem `bare = true`), mas devem sair em outro PR.

## Verificação depois do merge

- `gh run list -R brpl20/super_simples --workflow pages.yml` deve mostrar
  rodadas `schedule` várias vezes ao dia.
- No dia de um post agendado, conferir
  `curl -s https://supersimplesadvogados.com.br/sitemap.xml | grep <slug>`.
