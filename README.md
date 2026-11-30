# Controladoria 360

**Painel de controladoria que junta ERP financeiro, planilhas operacionais e o fechamento mensal num só lugar, com DRE por competência, fluxo de caixa e reporte à diretoria gerados a partir dos mesmos dados.**

> **Versão generalizada para portfólio.** O projeto foi desenvolvido para uma gestora de unidades de saúde que opera contratos públicos. Neste repositório não há nome da empresa, de pessoas nem números reais. Todas as telas mostram **dados fictícios** gerados por um script determinístico, e o código-fonte fica num repositório privado.

---

## Sumário

1. [Resumo executivo](#resumo-executivo)
2. [Problema de negócio](#problema-de-negócio)
3. [Solução](#solução)
4. [Telas](#telas)
5. [Como a informação flui](#como-a-informação-flui)
6. [Regras de negócio](#regras-de-negócio)
7. [Decisões de arquitetura](#decisões-de-arquitetura)
8. [Governança, segurança e privacidade](#governança-segurança-e-privacidade)
9. [Qualidade](#qualidade)
10. [Resultados e impacto](#resultados-e-impacto)
11. [Limitações e próximos passos](#limitações-e-próximos-passos)
12. [Tecnologias](#tecnologias)
13. [Competências demonstradas](#competências-demonstradas)
14. [Contato](#contato)

---

## Resumo executivo

| | |
|---|---|
| **Desafio** | A controladoria montava DRE, fluxo de caixa e reporte mensal à mão, cruzando um ERP financeiro, várias planilhas e o relatório de fechamento do time de operação. O resultado mudava conforme quem fazia a conta e chegava tarde à diretoria. |
| **Solução** | Um app web interno em Google Apps Script. Ele sincroniza o ERP, aplica regras fixas de deduplicação, classificação e competência, e mostra tudo num painel com perfis de acesso. |
| **Público** | Controladoria (operação diária), diretoria (leitura e reporte) e gestão de cada unidade. |
| **Como roda** | Dentro do Google Workspace da empresa: Apps Script, Planilhas Google e Drive. Não exige servidor próprio nem licença adicional. |
| **Entregas** | Painel com 9 telas, DRE por unidade e consolidada, fluxo de caixa diário com projeção, provisões semanais para a diretoria, registro do fechamento mensal e reporte executivo em PDF. |

## Problema de negócio

- **Caixa e competência misturados.** As unidades recebem e pagam os médicos com atraso que varia de 1 a 4 meses conforme o cliente. A DRE montada pelo extrato do banco mostrava meses com receita sem custo e meses com custo sem receita.
- **Duplicidade no ERP.** A API devolve o título e também a baixa dele na conta corrente. Somados, os valores dobram.
- **Movimentos que não são operação.** Transferências entre contas, parcelas de empréstimo e aportes inflavam entradas e saídas.
- **Fechamento disperso.** Os prazos de RPS, NF e folha, as remessas de pagamento, os retornos bancários e os riscos de cada unidade chegavam num documento de texto. Não havia histórico nem comparação entre meses.
- **Reporte manual.** O reporte à diretoria era montado à mão todo mês, a partir de números copiados de vários lugares.

## Solução

O painel responde às perguntas que a controladoria recebia toda semana:

- Qual é o resultado de cada unidade **no mês em que o serviço foi prestado**, e não no mês em que o dinheiro entrou?
- Quanto vai sair e entrar de caixa na próxima semana, e qual dia é o mais apertado?
- Quais competências ainda não foram pagas pelo cliente ou aos médicos?
- O fechamento do mês saiu no prazo? Quantos pagamentos voltaram do banco e por quê?
- Quanto de margem a unidade perdeu por trabalhar com a escala abaixo do dimensionado?

## Telas

> Todas as imagens vêm da demonstração com dados fictícios.

**Visão geral.** Mostra os quatro indicadores oficiais da área, as entregas do mês por prazo e as folhas de pagamento por unidade.
![Visão geral](img/01-visao-geral.png)

**DRE por projeto.** Mostra a DRE por competência, de cada unidade e consolidada, com variação contra o mês anterior. Há também uma visão gerencial em que a remuneração dos sócios participantes aparece como distribuição de lucro.
![DRE](img/02-dre.png)

**Fluxo de caixa diário.** Responde em que dia o saldo fica mais apertado. Mostra o realizado até hoje e a projeção a partir dos títulos em aberto e do histórico de cada categoria.
![Fluxo de caixa diário](img/03-fluxo-diario.png)

**Registro do fechamento.** É onde a controladoria lança o que o time de operação entregou:
- prazos previsto e realizado;
- NF e folha por tipo;
- remessas e retornos bancários;
- indicadores;
- projetado × realizado;
- valores evitados.

![Fechamento](img/04-fechamento.png)

**Fechamento no painel da unidade.** A mesma informação aparece para quem acompanha uma unidade específica.
![Fechamento por unidade](img/05-projeto-fechamento.png)

**Reporte executivo em PDF.** Tem um resumo gerado a partir dos números, seguido da seção de fechamento, que é paginada automaticamente.

| Resumo | Fechamento |
|---|---|
| ![Reporte, resumo](img/06-reporte-resumo.png) | ![Reporte, fechamento](img/07-reporte-fechamento.png) |

## Como a informação flui

![Arquitetura](img/00-arquitetura.png)

| Etapa | O que acontece | Ferramenta |
|---|---|---|
| 1. Sincronização | Lê títulos pagos desde janeiro e títulos em aberto de −90 a +120 dias, página a página | Apps Script + API REST do ERP |
| 2. Movimentos | Remove duplicidades e grava uma linha por movimento | Planilha-base (Planilhas Google) |
| 3. Base da DRE | Define projeto, linha da DRE e competência de cada lançamento e grava valores | Apps Script |
| 4. DRE | Aplica o de-para de categorias, o rateio da sede e o lucro presumido | Planilha da DRE (fórmulas) |
| 5. Leitura | Junta as fontes por perfil e guarda em cache, que é aquecido a cada 30 minutos | Apps Script (CacheService) |
| 6. Painel | A página abre com os dados embutidos, sem uma segunda chamada ao servidor | HtmlService |
| 7. Fechamento | A controladoria lança o relatório do time; prazos, riscos e totais ficam guardados | Painel → planilha-base |
| 8. Reportes | PDF executivo, PDF da área e provisões semanais, salvos na pasta do mês | html2canvas + jsPDF + Drive |

## Regras de negócio

### Competência de cada lançamento

```mermaid
flowchart TD
    A[Lançamento do ERP] --> B{Tem data de emissão?}
    B -- sim --> C{Pagamento depois da data de corte da categoria?}
    C -- sim ou sem corte --> D[Competência = mês da emissão]
    C -- não --> E[Competência = mês do pagamento − defasagem]
    B -- não --> E
    E --> F{Categoria de médicos ou receita?}
    F -- sim --> G[Usa a defasagem do projeto, por exemplo 2 meses]
    F -- não --> H[Usa a defasagem da categoria, normalmente 0]
```

A data de corte existe porque a emissão só passou a ser preenchida como competência a partir de um certo mês. Antes disso, ela era a data do lançamento. Se a emissão for corrigida no ERP, basta apagar o corte e a emissão passa a valer para o ano todo.

### Outras regras

| Regra | Como funciona |
|---|---|
| Duplicidade | A baixa em conta corrente que aponta para um título já listado fica de fora. Um mesmo título com a mesma data e o mesmo valor, um com parcela e outro sem, conta uma vez só. |
| Classes | Transferência entre contas, financiamento, investimento e pagamento devolvido saem do resultado operacional e aparecem num bloco à parte. |
| Competência em aberto | Se a folha ou a receita do mês fica abaixo de 40% da mediana da unidade, o mês é marcado como "competência em aberto" e os indicadores usam o último mês completo. |
| Fechamento | O atraso de cada etapa é a data realizada menos a prevista. O % de retorno é retornos ÷ pagamentos. A perda de margem é a margem realizada menos a potencial. Valores evitados somam no "R$ protegido". |
| Prazo sugerido | Quando o prazo previsto está vazio, a plataforma sugere a data da competência anterior mais um mês, limitada ao último dia do mês. |
| Riscos | Um risco aberto aparece em todos os reportes até ser resolvido. Depois disso, aparece uma última vez, no reporte do mês em que foi resolvido. |

## Decisões de arquitetura

| Decisão | Alternativas consideradas | Por que e quais os limites |
|---|---|---|
| Google Apps Script + Planilhas | BI comercial, banco SQL com app próprio | A empresa já usava o Workspace e as fontes eram planilhas. Não há custo de licença nem infraestrutura. O limite é o tempo de execução de 6 minutos. |
| Base da DRE gravada como **valores** | 60 mil fórmulas de busca na planilha | As fórmulas estouravam o limite de 6 minutos ao recalcular. Calcular no script e gravar uma vez resolveu. A contrapartida: uma mudança nas tabelas de regra só vale na próxima sincronização. |
| DRE em planilha com fórmulas | DRE calculada em código | A controladoria audita e ajusta a DRE sem depender de programador. O painel só lê o resultado. |
| Dados embutidos na página | Página vazia que busca os dados depois | A página abre com uma única ida ao servidor e o cache deixa a abertura rápida. |
| Página 100% ASCII | Arquivo com acentos | O HtmlService corrompe caracteres não ASCII e `//` dentro de scripts embutidos. Um script de build converte tudo e valida o arquivo antes de publicar. |
| Fechamento como JSON por competência e unidade | Uma coluna por campo | O modelo do relatório muda com o tempo. Um registro por célula aceita campos novos sem migrar a planilha. |

## Governança, segurança e privacidade

- **Acesso por e-mail Google**, com três perfis: administrador, diretoria com DRE e diretoria sem DRE. O servidor decide o que cada perfil recebe, sem depender da tela.
- **Credenciais do ERP e IDs de planilhas** ficam nas Propriedades do script, nunca no código nem nas planilhas.
- **Dados de pessoas:** o painel trabalha com contagens e totais. Os nomes de profissionais ficam nas fontes, com acesso restrito à controladoria.
- **Gravações** só são aceitas do administrador, com validação no servidor (por exemplo, links só do Drive).
- **Este case:** nomes, números, marcas e IDs foram removidos ou substituídos, e as imagens vêm de dados fictícios.

## Qualidade

Os testes automatizados (Node.js `node:test`) foram executados e passaram (13 de 13):

- **Deduplicação do ERP:** baixa de título já listado, parcela vazia e título liquidado repetido.
- **Competência:** emissão sem corte, defasagem do projeto antes do corte, lançamento sem emissão com virada de ano e categoria fora do de-para.
- **Fechamento:** totais, % de retorno, perda de margem, etapas atrasadas e prazo sugerido no fim do mês.
- **Competência em aberto:** mês com folha muito abaixo do normal.
- **Dados fictícios:** a DRE fecha a conta em todas as unidades e meses, a consolidada é a soma das unidades e o gerador é determinístico.
- **Ponta a ponta:** a demonstração abre no Chromium, percorre as telas sem erro e gera o reporte com a seção de fechamento.

Esses testes usam só dados fictícios. A integração com o ERP real e as planilhas reais foi validada em uso, na operação, e não por testes automatizados.

## Resultados e impacto

| Categoria | O que se pode afirmar |
|---|---|
| **Observado** | A DRE passou a ser calculada por competência, com regras únicas e auditáveis. Duplicidades do ERP que dobravam valores foram eliminadas da base. O reporte executivo e as provisões semanais passaram a sair do painel, sem montagem manual. |
| **Estimado** | Não há medida autorizada para divulgação. |
| **Demonstrativo** | Todos os números das telas deste repositório são fictícios. |
| **Benefício potencial** | Menos tempo de preparo do reporte mensal, decisões de caixa com uma semana de antecedência, histórico comparável de fechamento por unidade. |

**Como medir:**
- horas de preparo do reporte antes e depois;
- dias entre o fim do mês e a entrega da DRE;
- divergências de DRE encontradas depois da entrega;
- % de pagamentos efetivados na primeira tentativa;
- antecedência com que a diretoria vê a semana de caixa.

## Limitações e próximos passos

- **Competências em aberto:** dependem de o time lançar no ERP a NF e a folha em aberto com a emissão na competência. Sem isso, os meses ainda não pagos aparecem incompletos.
- **Limite do Apps Script:** o tempo de execução é de 6 minutos. Bases muito maiores vão pedir processamento em lotes ou um banco de dados.
- **Envio do reporte:** continua manual, por decisão da área.
- **Roadmap:**
  - conferência automática do fechamento contra o ERP;
  - alertas de competência atrasada;
  - DRE orçada × realizada;
  - exportação para BI.

## Tecnologias

Google Apps Script (V8) · Planilhas Google · Google Drive · HtmlService · CacheService · API REST de ERP financeiro · JavaScript sem framework · SVG para os gráficos · html2canvas + jsPDF · Python (build) · Node.js `node:test` · Playwright.

## Competências demonstradas

- **Controladoria:** DRE por competência no lucro presumido, rateio de custos da sede, fluxo de caixa e provisões, fechamento mensal.
- **Engenharia de dados:** integração com API paginada, deduplicação, classificação, cache e regras de competência auditáveis.
- **Produto:** desenho das telas a partir das perguntas da diretoria e reporte executivo automático.
- **Qualidade e governança:** testes das regras, dados sintéticos determinísticos, perfis de acesso e cuidado com dados sensíveis.

## Contato

**[SEU NOME]** · [LinkedIn](https://www.linkedin.com/in/[SEU-PERFIL]) · [SEU E-MAIL]

O código-fonte fica num repositório privado. O acesso pode ser liberado sob solicitação.

---

© [ANO] [SEU NOME]. Todos os direitos reservados.
