# FabrIQ — análise preditiva de falhas industriais

Pipeline de ciência de dados para identificar falhas mecânicas em equipamentos a partir de variáveis de sensores. O projeto atende às sete fases do enunciado: EDA, preparação dos dados, engenharia de atributos, divisão e balanceamento, escalonamento, comparação de hiperparâmetros e avaliação final.

## Conteúdo

- `analise_preditiva_falhas_industriais.ipynb` — notebook principal, organizado em sete fases e com gráficos, explicações e avaliação dos modelos.
- `data/manutencao_preditiva.csv` — base fornecida pelo usuário, com caminho relativo.
- `requirements.txt` — dependências Python com versões fixadas.

## Base de dados e licença

O CSV recebido contém 10.000 registros, cabeçalhos em português e indicadores binários de falha. A estrutura e os valores observados correspondem ao **AI4I 2020 Predictive Maintenance Dataset** do [UCI Machine Learning Repository, conjunto 601](https://archive.ics.uci.edu/dataset/601/ai4i), com medições ausentes: 500 linhas têm nulos nas quatro colunas de sensores temperatura do ar, temperatura do processo, velocidade e torque. O arquivo fornecido pelo usuário é mantido tal como recebido. O conjunto original do UCI é distribuído sob licença **CC BY 4.0**.

O link da pasta Google Drive do enunciado não ficou acessível durante a primeira preparação; a base recebida agora substitui a cópia oficial anterior. Se as anotações de Engenharia fornecidas pelo curso contiverem instruções adicionais além das colunas de vazamento descritas no enunciado, confira-as antes da entrega.

**Referência:** Matzka, S. (2020). *AI4I 2020 Predictive Maintenance Dataset*. UCI Machine Learning Repository. https://doi.org/10.24432/C5HS5C.

## Como executar

Requer Python 3.11 ou superior. No PowerShell, na pasta deste projeto:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter notebook analise_preditiva_falhas_industriais.ipynb
```

Execute as células de cima para baixo, mantendo `data/manutencao_preditiva.csv` no local indicado. O notebook usa somente caminhos relativos e fixa `random_state=42` para reprodutibilidade.

## Método

1. Examina dimensão, tipos, estatísticas descritivas, distribuições, desbalanceamento e correlações.
2. Verifica nulos e duplicatas antes de excluir identificadores; interpreta outliers sem descartá-los automaticamente.
3. Define `potencia_proporcional = velocidade_rotacao_rpm × torque_nm` e cria o atributo após a imputação.
4. Codifica `tipo` como ordinal (`L=0`, `M=1`, `H=2`), remove IDs e colunas de causa da falha para evitar data leakage, faz divisão estratificada 80/20, ajusta medianas apenas no treino e aplica Random Under Sampling somente no treino.
5. Ajusta StandardScaler apenas para atributos contínuos do KNN; deixa os atributos da árvore na escala original.
6. Compara `K=3, 5, 7` e profundidades `3, 5, None`, registrando acurácias de treino e teste.
7. Compara o melhor KNN e a melhor árvore com a acurácia da classe majoritária, e apresenta recall da classe de falha e matrizes de confusão.

## Limitações e melhorias

Com a base enviada, a árvore com profundidade 3 obteve 88,85% de acurácia e 77,94% de recall para falhas; o KNN com K=5 obteve 85,20% e 83,82%, respectivamente. A previsão constante de operação normal alcança 96,61% de acurácia, então nenhum modelo supera essa referência e não se recomenda implantação com os resultados atuais. Uma aplicação industrial deve definir os custos de falso negativo e falso positivo e validar com dados reais. Próximas melhorias incluem validação cruzada estratificada, busca de hiperparâmetros em conjunto de validação, métricas PR-AUC e calibração do limiar de alerta.

## Versionamento e publicação

Para a entrega da disciplina, publique o conteúdo deste diretório em um repositório GitHub público, mantendo o resultado final em `main` e incluindo a branch `develop` conforme o roteiro do curso. O link do vídeo e o link do repositório precisam ser submetidos no AVA pelo estudante; este projeto local não publica arquivos nem realiza a submissão.
