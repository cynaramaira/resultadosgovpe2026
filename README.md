# Painel de Apuração em Tempo Real: Eleições 2026 em Pernambuco (1º Turno)

Infográfico interativo desenvolvido por **Cynara Maíra** com auxílio de inteligência artificial para o portal **jamildo.com**.

![Prévia de Painel de Apuração em Tempo Real: Eleições 2026 em Pernambuco (1º Turno)](./preview.png)

## Para que serve
Painel jornalístico construído para acompanhar ao vivo a totalização oficial do 1º turno das eleições de 2026 em Pernambuco.

## O que o leitor encontra e consegue fazer
Exibe o percentual de seções apuradas, o horário oficial do TSE e os cards com fotos, partido, número e votação de cada candidato. O leitor pode alternar rapidamente entre cinco abas de cargo (`Presidente`, `Governador`, `Senador`, `Dep. Federal` e `Dep. Estadual`).

## Acesso online
- **Visualização interativa (GitHub Pages):** https://cynaramaira.github.io/resultadosgovpe2026/

## Onde foi usado no jamildo.com
Identificado em **3 matérias** do portal (da mais recente para a mais antiga):
- [Assista a apuração ao vivo das urnas na eleição de 2026 com análises sobre as disputas](https://jamildo.com/politica/assista-a-apuracao-ao-vivo-das-urnas-na-eleicao-de-2026-com-analises-sobre-as-disputas.html) (2026-10-04)
- [Jamildo.com fará live apurando resultado das eleições neste domingo (4)](https://jamildo.com/politica/jamildocom-fara-live-apurando-resultado-das-eleicoes-neste-domingo-4.html) (2026-10-03)
- [Apuração dos votos: acompanhe em tempo real votos para presidente, governador, senador e deputados](https://jamildo.com/politica/apuracao-dos-votos-acompanhe-em-tempo-real-votos-para-presidente-governador-senador-e-deputados.html) (2026-10-03)

## Como funciona por baixo dos panos
Página estática (`index.html`) preparada para ler os endpoints oficiais do TSE (`resultados.tse.jus.br`) durante a apuração ao vivo e manter o resultado consolidado em `apuracao_1t_2026_oficial.json` junto às fotos dos candidatos.

- **Tecnologias detectadas:** HTML5, CSS3 e JavaScript puro.
- **Arquivos principais:** `apuracao_1t_2026_oficial.json`, `foto_0001_13_lula.jpg`, `foto_0001_14_renan_santos.jpg`, `foto_0001_16_hertz_dias.jpg`, `foto_0001_21_edmilson_costa.jpg`, `foto_0001_22_flavio_bolsonaro.jpg` (e mais 19 arquivos).

## Fonte dos dados
- Tribunal Superior Eleitoral (TSE), apuração oficial de 2026.

---

> **Nota de transparência e automação:** O código deste repositório foi desenvolvido com auxílio de inteligência artificial como apoio à produção jornalística. Este `README.md` (incluindo a captura da prévia visual e o cruzamento com as matérias publicadas) foi gerado e padronizado de forma automatizada com o **Antigravity** a partir da leitura dos arquivos reais do repositório.
