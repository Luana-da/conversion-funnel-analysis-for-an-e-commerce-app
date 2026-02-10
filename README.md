# Análise de Testes A/A/B em Aplicativo de E-commerce

## Descrição do Projeto

Este projeto realiza uma análise completa de dados de eventos de um aplicativo de e-commerce, com foco em:
- **Limpeza e preparação de dados** de logs de eventos
- **Análise do funil de conversão** para identificar pontos críticos de abandono
- **Teste A/A/B** para validar se a alteração de fontes do aplicativo impactou o comportamento dos usuários

## Dataset

O arquivo `logs_exp_us.csv` contém logs de eventos do aplicativo com as seguintes colunas:
- **EventName**: Tipo de evento registrado
- **DeviceIDHash**: Identificador único do usuário
- **EventTimestamp**: Data e hora do evento (em formato UNIX timestamp)
- **ExpId**: Grupo experimental (246, 247 ou 248)

**Período de análise**: 25 de julho a 3 de setembro de 2019 (após limpeza: 1º de agosto a 3 de setembro)
**Total de eventos**: 241.298 eventos (após remoção de dados incompletos)
**Total de usuários**: 7.419 usuários

## Estrutura da Análise

### 1. Preparação dos Dados
- Carregamento do arquivo CSV com separador de tabulação
- Renomeação de colunas para melhor legibilidade
- Conversão de timestamps para formato de datetime
- Remoção de dados do período inicial com coleta incompleta (25/07 - 31/07)
- Criação de colunas auxiliares para data e datetime

### 2. Análise Exploratória
#### Eventos Identificados:
1. **MainScreenAppear** - Abertura do aplicativo
2. **OffersScreenAppear** - Visualização de ofertas
3. **CartScreenAppear** - Acesso ao carrinho de compras
4. **PaymentScreenSuccessful** - Compra concluída

#### Estatísticas Gerais:
- Média de 32,5 eventos por usuário
- Distribuição de eventos é consistente ao longo do período

### 3. Análise do Funil de Conversão

**Estatísticas do Funil:**

| Etapa | Usuários | % do Total | Conversão para Próxima |
|-------|----------|-----------|------------------------|
| Tela Principal | 7.419 | 100% | 62,0% |
| Visualização de Ofertas | 4.597 | 62,0% | 82,0% |
| Carrinho de Compras | 3.764 | 50,8% | 94,0% |
| Compra Concluída | 3.539 | 47,7% | - |

**Principais Achados:**
- A maior perda de usuários ocorre na **transição da tela inicial para ofertas** (38% de abandono)
- Após visualizar ofertas: 82% adicionam itens ao carrinho
- Taxa de conversão do carrinho para compra é excelente: 94%
- **Conclusão**: O principal ponto de melhoria está na experiência da tela inicial do aplicativo

### 4. Teste A/A/B

#### Design do Experimento:
- **Controle A (Grupo 246)**: 3.730 usuários - Fonte original
- **Controle A (Grupo 247)**: 3.689 usuários - Fonte original
- **Teste B (Grupo 248)**: 3.737 usuários - Fonte alterada

#### Análise A/A (Validação):
Um teste A/A foi realizado comparando os dois grupos de controle para garantir que a divisão dos usuários foi feita corretamente. Todos os eventos apresentaram **p-value > 0,05**, confirmando equivalência estatística entre os grupos.

#### Análise A/B (Teste da Nova Fonte):

| Evento | Taxa Controle | Taxa Teste | p-value | Significativo? |
|--------|--------------|-----------|---------|-----------------|
| Tutorial | 4,04% | 4,08% | 0,88 | Não |
| MainScreenAppear | 99,52% | 99,54% | 0,85 | Não |
| OffersScreenAppear | 61,61% | 61,69% | 0,92 | Não |
| CartScreenAppear | 50,54% | 50,50% | 0,98 | Não |
| PaymentScreenSuccessful | 47,18% | 46,55% | 0,60 | Não |

**Taxa de Conversão Final:**
- Controle: 47,18% (compras concluídas)
- Teste: 46,55% (compras concluídas)
- Diferença: -0,63 ponto percentual
- **Conclusão**: A alteração de fontes não teve impacto estatisticamente significativo

#### Correção de Múltiplos Testes:
- Total de testes realizados: 15 (5 eventos × 3 comparações)
- Nível de significância utilizado: α = 0,05 (5%)
- Correção de Bonferroni aplicada: α_corrigido = 0,05/15 = 0,003
- Resultado: Nenhum teste foi significativo mesmo após essa correção conservadora

## Conclusões Finais

1. **Validação do Experimento**: Os grupos de controle são estatisticamente equivalentes, validando a confiabilidade do experimento

2. **Impacto da Alterar de Fontes**: A alteração das fontes não causou diferenças estatisticamente significativas em nenhuma métrica de negócio

3. **Recomendação**: A decisão de manter ou implementar a nova fonte pode ser tomada com base em:
   - Critérios de design e identidade visual
   - Acessibilidade e legibilidade
   - Sem risco estatístico para as métricas de conversão

4. **Oportunidade de Melhoria**: O enfoque deveria estar em otimizar a **tela inicial do aplicativo** para aumentar a conversão para a visualização de ofertas

## Tecnologias Utilizadas

- **Python 3**: Análise e processamento de dados
- **Pandas**: Manipulação e transformação de dados
- **Matplotlib**: Visualizações
- **Statsmodels**: Testes estatísticos (proporções Z-test)

## Como Executar

1. Certifique-se de ter os arquivos `notebook.ipynb` e `logs_exp_us.csv` no mesmo diretório
2. Execute as células do notebook sequencialmente
3. As visualizações e resultados estatísticos serão exibidos ao longo da execução

## Referências Científicas

- Z-test para proporções (Statsmodels)
- Correção de Bonferroni para múltiplos testes
- Análise de funil de conversão
- Metodologia A/B Testing

## Autor

Análise realizada como projeto do módulo de Análise de Dados
