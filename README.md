# FabrIQ — análise preditiva de falhas industriais

Desenvolvi este pipeline de ciência de dados para identificar falhas mecânicas em equipamentos a partir de variáveis de sensores. Organizei o projeto nas sete fases do enunciado: EDA, preparação dos dados, engenharia de atributos, divisão e balanceamento, escalonamento, comparação de hiperparâmetros e avaliação final.

## Conteúdo

- `analise_preditiva_falhas_industriais.ipynb` — notebook principal, organizado em sete fases e com gráficos, explicações e avaliação dos modelos.
- `data/manutencao_preditiva.csv` — base fornecida pelo usuário, com caminho relativo.
- `requirements.txt` — dependências Python com versões fixadas.

## Base de dados

Usei o arquivo `data/manutencao_preditiva.csv` fornecido para a atividade como base de dados.

## Como executar

Requer Python 3.11 ou superior. No PowerShell, na pasta deste projeto:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter notebook analise_preditiva_falhas_industriais.ipynb
```

Execute as células de cima para baixo, mantendo `data/manutencao_preditiva.csv` no local indicado. Configurei o notebook para usar somente caminhos relativos e fixei `random_state=42` para tornar os resultados reprodutíveis.

## Método

1. Examinei a dimensão, os tipos, as estatísticas descritivas, as distribuições, o desbalanceamento e as correlações.
2. Verifiquei nulos e duplicatas antes de excluir identificadores; analisei os valores extremos sem descartá-los automaticamente.
3. Defini `potencia_proporcional = velocidade_rotacao_rpm × torque_nm` e criei esse atributo após a imputação.
4. Codifiquei `tipo` como ordinal (`L=0`, `M=1`, `H=2`), removi IDs e colunas de causa da falha para evitar data leakage, dividi os dados de forma estratificada em 80/20, ajustei as medianas somente no treino e apliquei Random Under Sampling somente no treino.
5. Ajustei StandardScaler apenas para os atributos contínuos do KNN e mantive os atributos da árvore na escala original.
6. Comparei `K=3, 5, 7` e profundidades `3, 5, None`, registrando as acurácias de treino e teste.
7. Comparei o melhor KNN e a melhor árvore com a acurácia da classe majoritária, e apresentei o recall da classe de falha e as matrizes de confusão.

## Limitações e melhorias

Com a base enviada, obtive 88,85% de acurácia e 77,94% de recall para falhas com a árvore de profundidade 3; com o KNN de `K=5`, obtive 85,20% de acurácia e 83,82% de recall. No conjunto de teste, constatei que a previsão constante de operação normal alcança 96,60% de acurácia. Como nenhum dos modelos supera essa referência, não recomendo implantá-los com os resultados atuais. Para uma aplicação industrial, eu definiria os custos de falsos negativos e falsos positivos e validaria o modelo com dados reais. Como próximos passos, eu incluiria validação cruzada estratificada, busca de hiperparâmetros em conjunto de validação, métricas PR-AUC e calibração do limiar de alerta.

## Versionamento e publicação

Para a entrega da disciplina, publique o conteúdo deste diretório em um repositório GitHub público, mantendo o resultado final em `main` e incluindo a branch `develop` conforme o roteiro do curso. O link do vídeo e o link do repositório precisam ser submetidos no AVA pelo estudante; este projeto local não publica arquivos nem realiza a submissão.
