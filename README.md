# Convocáveis 2030

Jogadores brasileiros em todas as ligas da base (Brasil, as cinco grandes da Europa, Portugal, Arábia, MLS e outras), numa escala comum de desempenho, por posição e idade em 2030.

Página: https://1921riuler.github.io/convocaveis-2030/

- **Dados:** API-Football. A página publica só métricas derivadas.
- **Conversão entre ligas:** fatores do [Quanto rende quem chega](https://1921riuler.github.io/quanto-rende/).
- **Código e método:** [base-futebol-br/analises/convocaveis](https://github.com/1921riuler/base-futebol-br/tree/main/analises/convocaveis).

Para atualizar, rode `python analises/ligas/fatores.py analises/ligas/fatores.json` e depois `python analises/convocaveis/analise.py ../convocaveis-2030/dados.json` na base, e faça o commit do `dados.json`.
