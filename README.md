# Replicação: Rocher, Hendrickx & de Montjoye (2019) com dados brasileiros

Este trabalho replica *Estimating the success of re-identifications in incomplete datasets using generative models* (Nature Communications, 2019) com microdados públicos brasileiros, usando o código oficial dos autores, [CorrectMatch.jl](https://github.com/computationalprivacy/CorrectMatch.jl).

Toda a análise está em um único notebook: **`replicacao_rocher2019_pnadc.ipynb`**.

## O que foi replicado

O artigo usa uma **cópula gaussiana** para estimar, a partir de uma amostra "anonimizada", quão reidentificáveis são as pessoas da população inteira. Refizemos os três experimentos principais:

| Experimento | Artigo | Resultado (PNADC) |
|---|---|---|
| Unicidade populacional Ξ, erro absoluto médio (MAE), modelo treinado na população | 0,028 | **0,025** |
| MAE de Ξ treinando em 1% / 0,1% da população | 0,029 / 0,058 | **0,024 / 0,074** |
| AUC da unicidade individual ξ (treino em 1%) | 0,89 | **0,79** |
| Taxa de falsas descobertas (FDR) com ξ̂ > 0,95 | 5,3% | **2,0%** |
| Reidentificação correta com 15 atributos | 99,98% dos americanos | **~100% dos adultos brasileiros** |

Combinações simples já são perigosas. Entre os 163 milhões de adultos brasileiros, *data de nascimento + sexo + estrato geográfico + nº de moradores* dá uma probabilidade média de 60% de reidentificação correta.

Figuras em `results/fig1.png` (unicidade populacional), `results/fig2.png` (ROC e calibração) e `results/fig3.png` (risco no Brasil).

## Escolha da base: PNAD Contínua (IBGE), 4º trimestre de 2025

- **Pública:** está disponível sem cadastro no FTP do IBGE.
- **Registros individuais:** ~500 mil pessoas por trimestre, sem nome nem CPF.
- **Atributos que alguém conhece de outra pessoa:** traz **data de nascimento completa, sexo e localização** (UF/estrato), o mesmo trio que reidentificou o governador William Weld no artigo (ZIP + data de nascimento + sexo). Traz também cor/raça, número de moradores, escolaridade, ocupação e faixa de renda.
- **É uma amostra de uma população conhecida:** cobre ~0,22% dos adultos, e os pesos amostrais dão o tamanho da população (163 milhões). Esse é o cenário "incompleto" do artigo e o análogo brasileiro do PUMS americano que os autores usaram.
- **Alternativas descartadas:** Censo 2010 e ENEM não trazem a data de nascimento completa; a RAIS pública não traz data de nascimento.

**Desenho.** Nos Exp. 1–2, os 356.634 adultos da PNAD fazem o papel de *população*, cuja unicidade verdadeira é conhecida, para validar o modelo sob amostragem. No Exp. 3, a PNAD passa a ser uma *amostra do Brasil* para estimar o risco dos 163 milhões de adultos.

## Como executar

```bash
python3 -m venv .venv && .venv/bin/pip install pandas numpy scikit-learn matplotlib pyarrow juliacall jupyter
brew install juliaup && juliaup add 1.11      # Julia ≥ 1.10
.venv/bin/jupyter notebook replicacao_rocher2019_pnadc.ipynb
```

Os dados vão junto no repositório: `data/pnadc_042025.parquet` (4,6 MB) contém todas as 498.494 pessoas do arquivo oficial, com as colunas usadas, e `data/doc/` traz o dicionário do IBGE. O zip original (222 MB) passa do limite do GitHub; se o parquet for apagado, o notebook baixa o zip do IBGE e o recria. O CorrectMatch.jl é instalado automaticamente. O `juliacall` substitui o `pycorrectmatch`, que depende do PyJulia e não funciona no Python ≥ 3.12; as funções chamadas são as mesmas do pacote Julia. Os resultados ficam em cache em `results/` (use `RECALCULAR = True` para refazer).
