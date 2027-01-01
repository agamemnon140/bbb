# 531 BBB Tracker

Acompanhamento do programa 5/3/1 Boring But Big, para o celular:
<https://agamemnon140.github.io/bbb/>

- Calcula as séries do dia a partir dos training maxes: aquecimento, as três séries principais
  (a última é AMRAP) e 5×10 a 50%, com as anilhas de cada lado da barra.
- Cronômetro de descanso entre as séries, com aviso sonoro.
- Avança sozinho de treino, semana e ciclo, e sobe os training maxes a cada ciclo.
- Histórico editável e programação dos próximos treinos.
- Instalável na tela de início; depois da primeira abertura funciona sem internet.

## Dados e backup

Ciclo, training maxes e histórico ficam só no navegador do aparelho (`localStorage`, chave
`bbb-v5`). Em **Ajustes → Backup**:

- **Exportar** gera `531bbb-backup-AAAA-MM-DD.json`. No celular abre a folha de compartilhar,
  para salvar em Arquivos, iCloud ou mandar por e-mail; no computador baixa o arquivo.
- **Importar** lê um arquivo desses, mostra o que ele contém e, confirmado, substitui os dados
  do aparelho.

## Arquivos

- `index.html`: o app inteiro. O código é JSX dentro da própria página, compilado no navegador
  pelo Babel, então não há etapa de build: editar o arquivo basta.
- `vendor/`: React, ReactDOM e Babel em versão fixa (ver `vendor/LEIA-ME.md`). A página não
  pede nada a outros servidores.
- `sw.js`: guarda tudo para uso offline e serve do cache primeiro. **A cada mudança no app,
  suba a versão em `CACHE`**, senão quem já instalou continua com a versão antiga.
- `531bbb.html`: endereço antigo do app; só redireciona para `index.html`.
- `manifest.json`, `icon-180.png`, `icon-512.png`: instalação na tela de início.
