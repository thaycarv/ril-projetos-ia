# Portfólio Ágil IA: Gestão e Facilitação Municipal

Plataforma executiva de governança e acompanhamento de carteira para programas municipais de inovação aberta e inteligência artificial.

> **Referência e Inspiração:** Projeto conceitual inspirado na estrutura do programa **Governos na Era da IA**, promovido pela **Rede de Inovação Local (RIL)**.

**Responsável Técnica e Metodológica:** Thayâne Carvalho (Gestão de Projetos & PMO)  
**Acesso em Produção:** [https://thaycarv.github.io/ril-projetos-ia/](https://thaycarv.github.io/ril-projetos-ia/)

---

## Propósito da Aplicação

O sistema organiza o acompanhamento simultâneo de **40 municípios brasileiros** e **400 lideranças locais** (10 multiplicadores por município), estruturando a jornada de modernização administrativa e inteligência artificial nas prefeituras.

---

## Estrutura e Funcionalidades Principais

A interface foi estruturada para oferecer leitura executiva rápida da carteira municipal:

### 1. Navegação e Papéis Municipais
* **Visões Principais:** alternador direto entre **Visão Geral** (Kanban interativo da carteira) e **Municípios** (ficha executiva individual).
* **Contador de Monitoramento:** rodapé da barra lateral exibindo o total de **40 municípios** acompanhados.
* **Papéis nos Municípios:**
  * **Liderança institucional:** autoridade máxima do município ou secretário(a) responsável pelo patrocínio da iniciativa.
  * **Articulador(a) local:** ponto de contato operacional e facilitador técnico interno na prefeitura.

### 2. Marco de Etapa no Programa
* Cada ficha exibe um **Selo de Marco de Etapa** com ícone temático no formato `Etapa no Programa: [X. Nome da Etapa Atual]`, consolidando o estágio real de avanço na jornada.

### 3. Ficha Executiva e Modal das 10 Lideranças
* No rodapé da ficha municipal, o botão **Equipe de 10 Lideranças Municipais (10 multiplicadores)** abre uma janela modal com a equipe completa, mantendo a ficha principal limpa.
* **Dados de cada multiplicador:**
  * **Nome, Cargo e Secretaria/Órgão**.
  * **Nível de Engajamento** (Alto, Médio, Baixo).
  * **E-mail institucional:** padrão oficial (`nome.sobrenome@cidade.uf.gov.br`), com link `mailto:`.
  * **Telefone e WhatsApp:** DDD correspondente ao estado no padrão `(XX) 9XXXX-XXXX`, com link `tel:`.
* Fechamento via botão `X`, botão `Fechar janela`, clique fora do modal ou tecla `Esc`.

### 4. Relatório Executivo do Município em PDF
* O botão **Baixar / Imprimir Relatório (PDF)** exporta o diagnóstico completo do município.
* Folha de estilo de impressão dedicada (`@media print`):
  * Oculta menus laterais, alternadores, botões interativos e modais.
  * Formata a ficha para folha A4 com alto contraste.
  * Inclui a tabela completa com os 10 multiplicadores municipais no documento impresso.

### 5. Seletor de Municípios e Faixa de KPIs Clicáveis
* **Seletor Suspenso:** permite alternar rapidamente entre os municípios com busca em tempo real e navegação anterior/próximo (`<` e `>`).
* **KPIs Clicáveis:** 4 cartões no topo que funcionam como filtros de 1 clique:
  1. *Municípios na Carteira* (40 municípios).
  2. *Pontos de Atenção* (filtra prefeituras com pendências críticas).
  3. *Diagnósticos Realizados* (avaliações de maturidade concluídas).
  4. *Ciclos Concluídos* (municípios que finalizaram a jornada).

---

## 🎨 Identidade Visual: Paleta Oliva Institucional Executivo

A interface adota a paleta **Oliva Institucional Executivo**, combinando sobriedade de governo, rigor técnico e conforto para uso contínuo:

| Elemento | Tom / Código Hex | Função na Interface |
| :--- | :--- | :--- |
| **Oliva Estratégico** | `#3D5C45` / `#4A6D53` | Cor primária, botões de ação e estados ativos |
| **Oliva Nobre Profundo** | `#1E2E23` / `#17231A` | Barra lateral, tipografia principal e contrastes fortes |
| **Sálvia Suave** | `#E5EDE6` | Fundo de selos, tags ativas e destaques delicados |
| **Fundo Cinza-Linho** | `#F4F6F4` | Fundo geral da aplicação com leitura suave |
| **Branco Puro** | `#FFFFFF` | Cartões executivos e superfícies destacadas |
| **Âmbar Ocre** | `#B8732A` | Pontos de atenção e alertas de alinhamento |
| **Verde Esmeralda Terroso**| `#2E7D52` | Ciclos concluídos e entregas validadas |

A aplicação conta também com suporte a Dark Mode coordenado em tons de oliva escuro e musgo noturno.

---

## As 5 Etapas da Jornada

1. **1. Entrada & Alinhamento:** Adesão formalizada, indicação dos 10 líderes municipais e primeiro encontro de sensibilização.
2. **2. Diagnóstico de IA:** Aplicação da matriz de maturidade em 4 dimensões (Governança, Ética/LGPD, Capacidade Técnica e Aplicação Prática) e escolha da trilha.
3. **3. Formação & Trilhas:** Oficinas práticas na plataforma do programa e capacitação dos servidores multiplicadores.
4. **4. Aplicação & Multiplicação:** Experimentação do caso de uso de IA na prefeitura e repasse de metodologia às equipes.
5. **5. Ciclo Concluído:** Resultados consolidados, síntese para a liderança e integração à comunidade de governos inovadores.

---

## 🛠️ Tecnologias e Arquitetura

* **React 19** + **TypeScript** (arquitetura modular com Context API para persistência local)
* **Vite 6** (build rápido e otimizado)
* **Lucide React** (iconografia padronizada e acessível)
* **Vitest** + **Testing Library** (suíte de testes automatizados com cobertura de fluxos)
* **GitHub Actions** + **GitHub Pages** (esteira de CI/CD para deploy contínuo na branch `main`)

---

## 📦 Como Executar o Projeto Localmente

```bash
# 1. Clonar o repositório
git clone https://github.com/thaycarv/ril-projetos-ia.git

# 2. Acessar a pasta do projeto
cd ril-projetos-ia

# 3. Instalar dependências
npm install

# 4. Executar linter e testes automatizados
npm run lint
npm test

# 5. Iniciar o ambiente de desenvolvimento local
npm run dev

# 6. Gerar a compilação final de produção
npm run build
```
