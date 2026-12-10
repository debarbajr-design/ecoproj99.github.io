# Histórico e Documentação do Desenvolvimento — EcoProj 99

**Instituição:** IFSul — Campus Sapucaia do Sul  
**Disciplina:** Fundamentos de Projetos  
**Aplicação:** EcoProj 99 — Calculadora Educacional de Avaliação de Ciclo de Vida (ACV) de Produtos  

---

## 1. Visão Geral e Objetivo Pedagógico

O **EcoProj 99** foi concebido para permitir que estudantes de graduação em Engenharia realizem Avaliações de Ciclo de Vida (ACV) simplificadas (*screening LCA*) nos produtos que estão projetando, utilizando a metodologia **Eco-indicator 99** adaptada à realidade industrial, logística, energética e ambiental brasileira.

O projeto foi estruturado em torno de quatro pilares:
1. **Acessibilidade Didática:** Dupla experiência de uso (**Modo Educativo** com dicas contextuais e alertas preventivos vs. **Modo Direto** para uso ágil).
2. **Rigor Metodológico:** Fluxo sistemático em 5 etapas (Unidade Funcional, Inventário/BOM, Uso, Transporte e Fim de Vida).
3. **Contextualização Nacional (Brasil):** Matriz elétrica do Sistema Interligado Nacional (SIN) com bandeiras tarifárias da ANEEL, modais de transporte rodoviário/ferroviário/aquaviário/aéreo e cenários alinhados à **Política Nacional de Resíduos Sólidos (PNRS — Lei nº 12.305/2010)**.
4. **Tomada de Decisão em Ecodesign:** Comparação lado a lado entre a concepção original (**Projeto A**) e a alternativa otimizada (**Projeto B**), aplicando a Análise de Pareto e a Regra de Significância do *Eco-indicator 99*.

> **💡 Dica de Uso Rápido:** Caso queira trabalhar com apenas um projeto, selecione a opção **Relatório Projeto B (Atual)** para gerar e imprimir o documento.

---

## 2. Síntese das Etapas de Construção

### Etapa 1 — Estruturação da Base de Dados Brasileira (Eco-indicator 99)
Consolidação dos fatores de impacto em **milipontos (mPt)** e **Pegada de Carbono (kg CO₂e)** divididos nas cinco etapas do ciclo de vida:
* **Material:** Metais ferrosos e não ferrosos (primários e reciclados), polímeros e elastômeros, materiais de construção, madeira, vidro, papel/papelão e **Componentes Comerciais Prontos (COTS)** padronizados por porte (**Pequeno, Médio e Grande** — motores elétricos, placas de circuito impresso PCI, ventoinhas, rolamentos, resistências elétricas, luminárias LED, fixadores, cabos, fontes chaveadas e baterias Li-ion).
* **Processo:** Transformação de polímeros (injeção, extrusão, termoformagem, impressão 3D FDM e SLA) e processos metalmecânicos/acabamento (laminação/dobra, estampagem/corte a laser, usinagem CNC, fundição sob pressão, soldagem, pintura eletrostática e zincagem).
* **Transporte:** Transporte rodoviário brasileiro (VUC, Toco, Truck, Carreta/Bitrem), automóvel/motocicleta, ferrovia, cabotagem, navegação fluvial e importação internacional (marítima e aérea), com calculadora auxiliar para conversão em **tkm**.
* **Energia (Fase de Uso):** Rede Brasil Baixa e Alta/Média Tensão (média anual SIN), bandeiras tarifárias ANEEL (Verde, Amarela, Vermelha P1/P2 e Escassez Hídrica), fontes renováveis (eólica, hidrelétrica, solar fotovoltaica, biomassa) e gerador diesel, com calculadora auxiliar para conversão em **kWh**.
* **Fim de Vida (PNRS):** Reciclagem mecânica/metalúrgica, compostagem, coprocessamento (CDR) e sistemas de Logística Reversa obrigatória (com créditos ambientais negativos) versus disposição final em aterro sanitário, aterro industrial Classe I e lixão.

### Etapa 2 — Definição de Identidade e Arquitetura da Aplicação
* **Identidade Institucional:** Definido o título **EcoProj 99** com o subtítulo institucional *"IFSul — Campus Sapucaia do Sul | Disciplina: Fundamentos de Projetos"*.
* **Exemplo Resolvido Integrado:** Implementado o carregamento automático com 1 clique do estudo de caso completo de uma **Cafeteira Elétrica Doméstica**, permitindo aos alunos explorar um inventário real antes de lançar seus próprios projetos.
* **Alertas Pedagógicos Preventivos:** Implementados pop-ups educativos para:
  * Inclusão de cavaco na usinagem CNC e suportes na impressão 3D;
  * Prevenção de dupla contagem ao utilizar matéria-prima 100% reciclada na entrada e crédito de reciclagem na saída;
  * Compreensão dos créditos negativos da PNRS;
  * Aplicação da **Regra de Significância** (10%–50% para materiais similares; >100% para materiais de naturezas distintas).

### Etapa 3 — Evolução Visual, Gráficos Divergentes e Comparador A vs. B
A partir da validação prática da primeira versão, foram incorporadas melhorias estruturais:
* **Separação das Abas 3 e 4:** Criação da aba **`3. Resultados & Ecodesign`** (KPIs, Análise de Pareto Top 5, Comparador A vs. B e Parecer Técnico) e da aba **`4. Gráficos`**.
* **Gráficos de Barras Horizontais Divergentes (SVG):** Implementação de gráficos vetoriais com eixo central em `0 mPt` (créditos negativos à esquerda e cargas positivas à direita) contemplando as 6 barras: **Material**, **Processo**, **Transporte**, **Energia**, **Fim de Vida** e **Total**, exibidos lado a lado na mesma escala durante a comparação.
* **Rastreamento Visual de Alterações no Inventário (Diff Engine):** Ao comparar Projeto A vs. Projeto B, o sistema identifica automaticamente:
  * Itens removidos do Projeto A (destacados em **cinza claro** com tag `Retirado (Proj. A)`);
  * Itens adicionados ou modificados no Projeto B (destacados em **laranja claro** com tag `Adicionado (Proj. B)` / `Alterado (Proj. B)` e detalhamento do valor anterior).

### Etapa 4 — Geração de Relatórios PDF Independentes e Material de Apoio
* **Três Modos de Relatório:** Implementação de geração independente para **Relatório Projeto A (Base)**, **Relatório Projeto B (Atual)** e **Relatório Comparativo (A vs. B)**.
* **Exportação Vetorial Robusta (`jsPDF` + `jsPDF-AutoTable`):** Garantia de geração direta de arquivos `.pdf` multipáginas com gráficos vetoriais desenhados nativamente, tabelas coloridas de inventário e **Parecer Técnico integral sem cortes**, além de pré-visualização A4 e impressão em nova aba via Blob URL.
* **Publicação e Material Didático:** Hospedagem gratuita no **GitHub Pages** (`index.html`) e criação do **Manual do Aluno (`manual_ecoproj99_moodle.html`)** formatado para disponibilização no Moodle.

---

## 3. Resumo dos Arquivos do Projeto

| Arquivo | Finalidade | Onde Utilizar |
| :--- | :--- | :--- |
| `index.html` | Aplicação Web completa (calculadora, base de dados Brasil, gráficos SVG, comparador A/B e gerador de PDF). | Publicação no **GitHub Pages** para gerar o link da turma. |
| `manual_ecoproj99_moodle.html` | Guia Prático do Aluno em 3 páginas A4 com o passo a passo de uso da ferramenta. | Upload direto no **Moodle** (ou impressão em PDF) como material de apoio da disciplina. |
| `README.md` | Documentação técnica e pedagógica do desenvolvimento da ferramenta. | Página principal do repositório no **GitHub**. |

---

## 4. Guia Rápido de Publicação no GitHub Pages

1. Crie um repositório público no GitHub (ex.: `ecoproj99-ifsul`).
2. Renomeie o arquivo principal da calculadora para **`index.html`** e faça o upload para a raiz do repositório.
3. Acesse **Settings → Pages**, selecione a branch **`main`** (pasta `/ (root)`) e clique em **Save**.
4. Compartilhe o link gerado (`https://<seu-usuario>.github.io/ecoproj99-ifsul/`) junto com o **Manual do Aluno** no Moodle da disciplina.
