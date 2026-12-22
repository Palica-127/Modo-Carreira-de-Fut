# Habite-se 10

Jogo de carreira de craque de futebol em um único HTML, sem dependências.

## Como trabalhar comigo
- Eu não programo. Fale em português simples; termo técnico, só explicado em uma frase. As decisões técnicas são suas: diga em uma linha o que escolheu.
- Pedido grande: diga em uma ou duas frases o que vai fazer e siga até o fim. Pare para perguntar só se faltar uma regra que só eu sei, se algo puder apagar dados ou custar dinheiro.
- Testes: teste o que mudou, uma vez. Rode a bateria completa uma vez só, no fim. Não repita teste que já passou nem faça comparações de desempenho sem eu pedir.
- Visual: não entregue o básico. Capriche no acabamento e confira a tela pronta em uma captura.
- Ajuste pequeno (texto, cor, número): faça direto e confira você mesmo, sem subagente. Subagentes (designer, programador, game-dev, testador, notas) são para trabalho grande.
- GitHub: commit e push só depois que eu aprovar.
- Ao terminar: o que mudou, o que foi testado e o que ficou faltando, em poucas frases.

## Como o projeto funciona
- Edite só em `src/` e rode `python3 build.py`. `pro-football-career.html` é gerado; `index.html` é a cópia dele para o site: atualize os dois.
- Os HTML passam de 3 MB: nunca leia inteiros.
- Os arquivos de `src/` são juntados num só: antes de criar uma constante ou função, procure se o nome já existe.
- `README.md` traz a estrutura, as regras de acesso e rebaixamento e as fontes dos dados.

## Cuidados
- Save em `localStorage` (chave `h10`): mudou o formato, crie a conversão do save antigo.
- Dados reais (elencos, campeões, regras de liga) só com fonte.

## Testar
- `node test_engine.js`; mudou o balanceamento, também `node test_batch.js`; mudou tela, `node smoke.js` dentro de `tools/` (precisa de jsdom).

## Memória no Obsidian
Decisão, regra ou ideia que valha lembrar daqui a um mês: ao terminar a tarefa, chame o agente **notas** uma vez para registrar em `D:\Claude\Sélebru`, na pasta deste projeto em `Projetos/` (Habite-se 10). Sem acesso à pasta, avise em uma linha e siga.
