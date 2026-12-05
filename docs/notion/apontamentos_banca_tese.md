# Apontamentos da banca – Proposta de Tese

Fontes: arguição da banca (Profa. Lilian e Prof. Joel), observações da orientadora (Mariana) e revisão do ERAMIA 2026. Prioridade entre colchetes.

## Escopo e narrativa

- [ ] **[Alta]** Afunilar o escopo no resumo, introdução e objetivos (dados tabulares, classificação binária supervisionada) — _Banca – Lilian_ · Seção: Resumo; 1.3
    - O leitor só descobre o tipo de dado e de tarefa no Cap. 4. Deixar explícito desde o título/resumo que não há imagem nem texto.
- [ ] **[Alta]** Decidir o alinhamento entre a narrativa (saúde) e os datasets (Adult e COMPAS não são de saúde) — _Banca – Lilian_ · Seção: 1.1; 4.1
    - Opção A: narrativa genérica de fairness em domínios de alto impacto. Opção B: usar só bases de saúde (SUS: SINASC, SIH, SRAG) e retirar Adult/COMPAS ou levá-los a apêndice. Decidir com a orientadora.
- [ ] **[Alta]** Incluir perguntas de pesquisa ou hipóteses na introdução e retomá-las na conclusão — _Banca – Lilian_ · Seção: 1.2; 1.3; Conclusão
    - Prática esperada em tese de doutorado. Cada pergunta deve ter um experimento que a responda.
- [ ] **[Média]** Reestruturar o documento: experimentos preliminares como estudo diagnóstico ou apêndice — _Banca – Lilian; Orientadora_ · Seção: Cap. 4; Cap. 5
    - Os experimentos atuais motivam a proposta e não a validam. Renomear (ex.: estudo exploratório/diagnóstico) ou mover para apêndice e focar a defesa na proposta implementada.
- [ ] **[Alta]** Escrever a frase-síntese da contribuição original e a resposta à crítica de contribuição integrativa/incremental — _Banca – Joel_ · Seção: 1.4
    - NSGA, GRL e SHAP já existem isoladamente em fairness. A originalidade precisa estar no tratamento interseccional e no apoio à decisão. Usar como provocação permanente (revisor 2).

## Fundamentação teórica

- [ ] **[Média]** Revisar as afirmações sobre teoremas da impossibilidade — _Banca – Joel_ · Seção: 2.3.4; 3.2.3
    - Os teoremas mostram incompatibilidade de critérios específicos sob hipóteses específicas, não perda necessária de acurácia. Um modelo subótimo pode melhorar desempenho e equidade ao mesmo tempo.
- [ ] **[Média]** Explicitar que a fronteira de Pareto é contextual ao espaço de busca — _Banca – Joel_ · Seção: 5.1
    - A fronteira vale para a família de modelos, as perdas e as métricas escolhidas. Pode haver soluções melhores fora desse espaço. Registrar como limitação.
- [ ] **[Média]** Discutir os casos degenerados do Gradient Reversal Layer (GRL) — _Banca – Joel_ · Seção: 5.1
    - As camadas compartilhadas podem convergir para o ótimo oposto em relação ao atributo sensível. Buscar a literatura sobre isso e prever monitoramento (ex.: acurácia do adversário ao longo do treino).
- [ ] **[Baixa]** Justificar o limite superior λmax do espaço de decisão — _Banca – Lilian_ · Seção: 5.1 (p. 103); 4.3.1
    - X = [0, λmax]^N. Registrar no texto o critério de escolha de λmax e da faixa 0–4 usada no MLP.
- [ ] **[Alta]** Definir e explicitar o critério de grupo privilegiado/desprivilegiado — _Banca – Lilian_ · Seção: 4.2 (p. 74); 4.4
    - O critério de maior taxa de sucesso gera resultados contraintuitivos em alguns cortes do Adult. Escolher entre a convenção da literatura e a definição estatística pelos dados, justificar e aplicar igual a todos os datasets.
- [ ] **[Alta]** Separar viés de mensuração/registro da desigualdade real no desfecho — _Revisor 3 – ERAMIA_ · Seção: 2.3.1; 4.1.3
    - Desfechos clínicos reais (baixo peso, óbito) não são decisões institucionais. Mitigar viés sobre um rótulo correto apaga uma desigualdade verdadeira. Dizer qual dos dois a auditoria mede e as implicações para a mitigação.
- [ ] **[Alta]** Conferir as equações das métricas de dados e citar a origem da CDDL — _Revisor 3 – ERAMIA_ · Seção: 2.3.2.1
    - CDDL: Wachter, Mittelstadt e Russell (2021); operacionalização no SageMaker Clarify mede composição, não diferença de taxas. Garantir que a definição usada na tese bate com a fórmula citada.
- [ ] **[Média]** Reclassificar Distribuição de Classes e Desbalanceamento como avaliação de desbalanceamento, não como medida de viés — _Orientadora – Mariana_ · Seção: 2.3.2.1; 4.2
- [ ] **[Média]** Incluir métricas de justiça individual — _Orientadora – Mariana_ · Seção: 2.3.2; 4.3.2
    - Complementar as métricas de grupo (ex.: consistência por vizinhança).
- [ ] **[Média]** Discutir proxies: no Adult, relacionamento carrega informação de gênero; introduzir o V de Cramér — _Orientadora – Mariana_ · Seção: 4.1.1; 4.4.1

## Revisão de literatura

- [ ] **[Alta]** Atualizar a revisão de literatura (2024–2026) até o início de 2027 — _Banca – Lilian; Cronograma_ · Seção: Cap. 3
    - A revisão atual vai até 2024. A área cresce rápido com a regulação de IA. Procurar técnicas parecidas com a proposta, novos datasets e novas métricas.
- [ ] **[Baixa]** Configurar alertas automáticos no Google Scholar para os temas da tese — _Banca – Lilian_ · Seção: —
    - Ex.: intersectional fairness, multi-objective fairness, adversarial debiasing, fairness healthcare.
- [ ] **[Alta]** Levantar os métodos estado da arte (MOO e adversariais) para fairness que servirão de baselines — _Banca – Lilian_ · Seção: Cap. 3; Cap. 5
    - Revisores vão pedir comparação com métodos publicados que seguem o mesmo caminho.
- [ ] **[Média]** Verificar as versões mais recentes de algoritmos multiobjetivo e justificar a escolha — _Banca – Lilian_ · Seção: 2.4.1; 5.1
    - Comparar NSGA-II com NSGA-III e variantes posteriores. Justificar por que o algoritmo escolhido é adequado aos dados e ao número de objetivos.
- [ ] **[Alta]** Pesquisar como a literatura de fairness trata bases muito desbalanceadas — _Banca – Lilian_ · Seção: 4.1.3; 5
    - Under/oversampling, reponderação e variantes com consciência de equidade. A eficácia depende do caso. Base para a decisão sobre o SINASC.
- [ ] **[Média]** Ampliar a bibliografia de fairness interseccional e de epidemiologia perinatal brasileira — _Revisor 3 – ERAMIA_ · Seção: Cap. 2; Cap. 3; 4.4.3
    - A epidemiologia brasileira sobre desigualdade racial em desfecho perinatal dá magnitudes conhecidas para comparar com os resultados.

## Dados e pré-processamento

- [ ] **[Alta]** Usar dados do SUS atualizados — _Orientadora – Mariana_ · Seção: 4.1.3
    - Ver o link enviado pelo Luís.
- [ ] **[Alta]** Refazer os experimentos com todas as features (COMPAS, SINASC e demais) no PCAD — _Banca – Lilian; Orientadora – Mariana_ · Seção: 4.1; 4.4
    - Hoje ficaram 6 features no COMPAS e 5 no SINASC, o que derrubou o desempenho (ex.: ROC-AUC 0,53). Incluir mais atributos de entrada.
- [ ] **[Alta]** Definir a estratégia para o desbalanceamento extremo (90/10) do SINASC — _Banca – Lilian_ · Seção: 4.1.3; 4.4.3
    - Os modelos passaram a prever só a classe majoritária e as métricas de equidade pareceram perfeitas. Decidir e justificar (amostragem, reponderação, limiar, métricas sensíveis a desbalanceamento).
- [ ] **[Alta]** Relatar as perdas da limpeza: quantos registros caíram, por variável e por motivo — _Revisor 3 – ERAMIA_ · Seção: 4.1.3
    - A ausência em raça/cor e evolução não é aleatória. Comparar a distribuição de quem saiu com a de quem ficou e discutir o efeito na disparidade medida.
- [ ] **[Alta]** Definir as categorias de raça/cor e o tratamento de amarela e indígena — _Revisor 3 – ERAMIA_ · Seção: 4.1.3
    - Black = só preta ou preta + parda (convenção na saúde)? Gestantes indígenas costumam ter os piores indicadores e não podem sumir da análise sem justificativa.
- [ ] **[Média]** Rever o corte de idade materna (adolescentes no grupo de referência) — _Revisor 3 – ERAMIA_ · Seção: 4.1.3
    - Usar três faixas (ex.: ≤19, 20–34, ≥35), pois adolescentes têm risco elevado de prematuridade e baixo peso.
- [ ] **[Alta]** Conferir o cálculo de escolaridade (grupo desprivilegiado N/A) — _Revisor 3 – ERAMIA_ · Seção: 4.4.3
    - No artigo, a tabela trazia N/A no grupo desprivilegiado de escolaridade. Verificar se o mesmo ocorre na tese antes de manter a interpretação.
- [ ] **[Baixa]** Registrar a data de extração e a versão dos dados do DATASUS — _Revisor 3 – ERAMIA_ · Seção: 4.1.3
    - O DATASUS republica bases com correções.
- [ ] **[Média]** Incluir declaração sobre uso de microdados públicos anonimizados e dispensa de CEP — _Revisor 3 – ERAMIA_ · Seção: 4.1
    - Citar a norma aplicável (Res. CNS 510/2016, art. 1º, parágrafo único) e a LGPD. Confirmar o enquadramento com a orientadora.

## Protocolo experimental

- [ ] **[Alta]** Padronizar o protocolo: CV aninhada e busca de hiperparâmetros também no MLP — _Banca – Lilian_ · Seção: 4.3.1
    - Hoje o MLP usa arquitetura fixa e CV simples. Mesmo critério para todos os classificadores.
- [ ] **[Alta]** Criar conjunto de validação separado (treino/validação/teste) para a busca multiobjetivo — _Banca – Lilian_ · Seção: 5.1; 5.2
    - A evolução do NSGA deve ser mostrada na validação. O teste fica só para a avaliação final.
- [ ] **[Alta]** Tratar a variabilidade estocástica: múltiplas seeds com média e desvio padrão — _Banca – Joel_ · Seção: 5.1; 5.2
    - O mesmo λ pode dar resultados diferentes conforme a inicialização. Estimar e prever o custo computacional adicional.
- [ ] **[Alta]** Usar bootstrap para intervalos de confiança das métricas — _Orientadora – Mariana; Revisor 3 – ERAMIA_ · Seção: 4.2; 4.4
    - Essencial em subgrupos pequenos (ex.: poucos óbitos por célula no SINAN).
- [ ] **[Alta]** Reportar n e número de eventos por subgrupo interseccional, com taxa de sucesso e DI de cada célula — _Revisor 3 – ERAMIA_ · Seção: 4.2; 4.4.3
    - Tabela de subgrupos cruzados contra o grupo de referência.
- [ ] **[Média]** Adicionar a coluna DD (disparidade sem condicionamento) nas tabelas de CDDL — _Orientadora – Mariana_ · Seção: 4.2; 4.4
    - A CDDL só é interpretável comparada à disparidade antes do condicionamento. Mesma fórmula, sobre a base inteira.
- [ ] **[Média]** Comparar diretamente o DI marginal com o DI do pior subgrupo interseccional — _Revisor 3 – ERAMIA_ · Seção: 4.4; 4.5
    - Já feito no artigo do ERAMIA: levar para a tese.
- [ ] **[Alta]** Usar as métricas interseccionais da Seção 2.3.3.2 nos experimentos — _Orientadora – Mariana_ · Seção: 2.3.3.2; 4.3.2; 5
- [ ] **[Alta]** Comparar a função de perda otimizando atributos isolados e interseções — _Orientadora – Mariana_ · Seção: 5.1
- [ ] **[Alta]** Comparar a proposta com os baselines estado da arte levantados — _Banca – Lilian_ · Seção: Cap. 5; Cap. de resultados
    - Depende do levantamento de baselines na revisão.
- [ ] **[Alta]** Definir o número de objetivos e o algoritmo (NSGA-II vs NSGA-III), com experimento incremental — _Banca – Lilian_ · Seção: 5.1
    - Desempenho + 2 atributos sensíveis já são 3 objetivos. Testar uma versão simples e ir acrescentando objetivos para ver o efeito.
- [ ] **[Baixa]** Avaliar eficiência computacional como objetivo e alternativas adaptativas não evolutivas — _Banca – Joel_ · Seção: 5.2
    - Métodos que mantêm um conjunto de soluções e focam nas regiões sub-representadas do espaço de preferência.

## Proposta (arquitetura)

- [ ] **[Alta]** Rever a estratégia de SHAP com os atributos protegidos removidos da entrada — _Banca – Lilian; Banca – Joel_ · Seção: 5.1; 2.5.2
    - Sem os atributos na entrada, o SHAP não mostra a influência deles. Definir alternativa (ex.: manter atributos no modelo explicado, analisar proxies ou a representação compartilhada).
- [ ] **[Alta]** Criar estratégia para selecionar uma ou poucas soluções da fronteira de Pareto para o profissional — _Banca – Lilian; Banca – Joel_ · Seção: 5.1
    - Uma fronteira com dezenas de pontos não ajuda o profissional de saúde. Camada de apoio à decisão (ex.: critério de seleção, restrições de equidade, preferências do usuário).
- [ ] **[Alta]** Investigar quando a mitigação marginal falha e como controlar a dependência residual interseccional — _Banca – Joel_ · Seção: 5.1
    - Possível contribuição central. Ideia: adversários marginais de baixo custo + auditor de disparidade conjunta que só adiciona pressão quando há resíduo interseccional.
- [ ] **[Alta]** Prever salvaguardas contra soluções que otimizam só as margens ou triviais — _Banca – Joel_ · Seção: 5.1; 5.2
    - Ex.: modelo que prevê sempre a classe majoritária (caso SINASC). Incluir checagens de soluções degeneradas na fronteira.

## Visualização e reprodutibilidade

- [ ] **[Média]** Incluir mapa de calor da taxa de sucesso por subgrupo (ex.: raça × escolaridade) — _Revisor 3 – ERAMIA_ · Seção: 4.2; 4.4.3
- [ ] **[Média]** Publicar o repositório de código (anônimo na submissão, real após o aceite) — _Revisor 3 – ERAMIA_ · Seção: 4.3; Apêndice
    - Para revisão duplo-cega usar Anonymous GitHub.
- [ ] **[Baixa]** Revisar nomenclatura das tabelas (Proxy Variable → Conditioning Variable) e erros de digitação — _Revisor 3 – ERAMIA_ · Seção: 4.2; 4.4
    - Proxy é a variável que substitui o atributo protegido, não a de estratificação.

## Administrativo e cronograma

- [ ] **[Média]** Receber e incorporar os comentários escritos da Lilian no PDF — _Banca – Lilian_ · Seção: —
    - Ela vai enviar o texto anotado com as páginas exatas.
- [ ] **[Baixa]** Conversar com o Joel sobre a abordagem multiobjetivo adaptativa (possível colaboração) — _Banca – Joel; Orientadora – Mariana_ · Seção: —
- [ ] **[Alta]** Implementar e avaliar a arquitetura proposta (experimentos nov/2026 a jun/2027) — _Cronograma_ · Seção: 5.3
- [ ] **[Alta]** Submeter artigo Qualis A3 (mai–ago/2027) — _Cronograma_ · Seção: 5.3
    - Requisito para a defesa.
- [ ] **[Média]** Agradecer o PCAD nas publicações e enviar os DOIs — _Uso do PCAD_ · Seção: —
    - Exigência do uso do cluster.
- [ ] **[Alta]** Escrever a tese e defender (nov/2027) — _Cronograma_ · Seção: 5.3
