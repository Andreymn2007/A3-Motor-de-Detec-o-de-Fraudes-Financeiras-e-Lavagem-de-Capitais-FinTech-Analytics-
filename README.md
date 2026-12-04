# FinTech Analytics
### Motor de Detecção de Fraudes Financeiras e Lavagem de Capitais

**Centro Universitário FG — UNIFG**

**Avaliação A3 — Projeto Prático Integrador**  
**Disciplina:** Matemática Computacional Aplicada (2026.2)  
**Professor:** Ciro Chaves  
**Equipe:** EQ01

---

## Sobre o projeto

O FinTech Analytics é um projeto desenvolvido para a avaliação A3 da disciplina de Matemática Computacional Aplicada.

A proposta é desenvolver um pipeline computacional e matemático em Python para analisar operações financeiras e identificar possíveis irregularidades.

O projeto considera quatro áreas de análise: segurança dos dispositivos, integridade dos dados cadastrais, comportamento estatístico das transações e relações entre contas por meio de grafos direcionados.

## Etapas do projeto

### 1. Auditoria de Baixo Nível e Conjuntos
- Análise dos registradores hexadecimais de segurança dos dispositivos.
- Identificação de divergências nos mecanismos de autenticação.
- Identificação de dispositivos compartilhados por diferentes contas.

### 2. Integridade Cadastral e Álgebra Relacional
- Comparação entre operações de validação estrita e preservação integral dos registros.
- Identificação de contas não cadastradas e operações irregulares.
- Análise de contas cadastradas sem movimentações e contas que operam sem cadastro.

### 3. Espaço Combinatório, Probabilidade e Estatística
- Cálculo de combinações possíveis e identificação de lacunas amostrais.
- Análise de probabilidades condicionais de alertas financeiros.
- Comparação entre média e mediana, além da análise de dispersão dos valores por região.

### 4. Relações Binárias e Grafos Direcionados
- Construção da matriz de adjacência das contas investigadas.
- Identificação de transferências para a própria conta.
- Detecção de transferências recíprocas entre contas.
- Rastreamento de ciclos de triangulação financeira.
- Visualização gráfica das relações entre as contas investigadas.

## Dados do projeto

Cada equipe trabalha com uma base de dados própria, gerada a partir de uma semente determinística calculada pela soma dos registros acadêmicos dos integrantes.

**Dados oficiais da EQ01:**

| Informação | Valor |
|---|---|
| Semente (Seq) | `4050456347` |
| CONFIG_BASE | `0x1B` |
| CONFIG_COMPLIANCE | `0x0B` |

A geração dos dados é realizada pelo script `gerador_fintech.py`, fornecido pelo professor, produzindo três arquivos:

- `contas_clientes.csv`
- `sessoes_dispositivos.csv`
- `transacoes_financeiras.csv`

## Tecnologias utilizadas

- Python 3
- Pandas
- NetworkX
- Matplotlib
- Jupyter Notebook

## Estrutura da análise

O desenvolvimento segue as quatro etapas estabelecidas no guia oficial da avaliação A3, utilizando operações vetorizadas com Pandas e os conceitos matemáticos apresentados na disciplina.

## Equipe de desenvolvimento

**Equipe EQ01 — UNIFG**

| Integrante | Registro Acadêmico | Curso |
|---|---|---|
| Andrey Menezes | 1012613471 | Ciência da Computação (CCP) |
| Ayrton Cesar Gonçalves dos Santos Junior | 1012616526 | ADS |
| Breno Henrique Vieira Silva | 1012613521 | ADS |
| Caio Santos Fraga | 1012612829 | ADS |

## Entrega

O projeto será disponibilizado neste repositório GitHub, contendo o código-fonte, os arquivos CSV gerados pela semente da equipe e o notebook executável `projeto_a3_fintech.ipynb`, conforme as orientações do professor.



*Projeto acadêmico desenvolvido como parte da Avaliação A3 da disciplina de Matemática Computacional Aplicada — Centro Universitário FG (UNIFG).* 
