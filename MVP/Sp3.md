# 📌 MVP 
## Mapeamento do Ecossistema Industrial e de Serviços da Região de São José dos Campos.   

## 🎯 Objetivo do MVP

- Desenvolver e validar uma solução de Business Intelligence, composta por painéis interativos em Power BI e um repositório técnico documentado, capaz de consolidar, filtrar e visualizar dados empresariais (Razões Sociais e CNAEs) e demográficos da empregabilidade de São José dos Campos. O produto mínimo viável visa proporcionar aos analistas uma consulta ágil e rastreável do ecossistema econômico local, embasando a análise setorial e a tomada de decisões estratégicas voltadas ao desenvolvimento tecnológico e econômico do município.

---

## 📝 Descrição da Solução  
- Painel de Visão Setorial e Empresarial: Módulo dedicado à exibição estruturada dos principais setores econômicos locais (classificados por CNAE) vinculados às respectivas Razões Sociais e naturezas jurídicas, permitindo identificar polos de concentração produtiva, potenciais parceiros.
- Análise de perfil demográfico da mão de obra: Conjunto de visualizações gráficas comparativas sobre as características sociodemográficas dos vínculos empregatícios abrangendo distribuição por sexo, faixa de escolaridade e volume de trabalhadores por segmento, de modo a evidenciar predominâncias, e eventuais lacunas de qualificação profissional.
- Sistema de Filtragem Dinâmica (Segmentadores): Mecanismo de controles interativos transversais que permite cruzar múltiplas informações (setor econômico, escolaridade, sexo, natureza jurídica e recorte regional/CEP.
- Catálogo de Dados e Documentação Técnica: Composto pela documentação no repositório GitHub e a rastreabilidade das fontes oficiais utilizadas com anexo de evidência com link do Power Bi.


---

## 👥 Personas / Usuários-Alvo 
- **Analista de dados:** Funcionário que busca certas informações a fim de interpretá-las e obter insights acerca da cidade de São José dos Campos, Visualizar os principais setores e classes economicas da cidade e Dificuldade de interpratação dos dados a partir do banco de dados incial por falta de clareza e identificação de informaçoes lá contidas  

---

## 🔑 User Stories (Backlog do MVP)

| Rank | Prioridade | User Story | Sprint |                                                    
|-----|----------|------------------------------------------------------------------------|------------|
| 6  | Alta |Como analista, quero consultar os dados tratados através de gráficos e dashboards dedicados e estruturados apropriadamente, para facilitar sua visualização e compreensão.   | 3|
| 9 | Média | Como analista, quero identificar as Razões Sociais associadas aos principais setores econômicos da região, para complementar análises de empregabilidade e aprofundar pesquisas e contato com empresas de meu interesse. | 3 |
| 10 | Média |Como analista, quero visualizar através de gráficos os perfis dos empregados, tal como sexo, e escolaridade relacionados a diferentes parâmetros, para interpretar e comparar suas participações e predominância na região com maior facilidade. | 3 |
| 12 | Média | Como analista, quero agrupar informações relevantes de meu interesse sobre cada setor econômico analisado através de elementos filtragem para facilitar a tomada de decisões futuras em relação ao desenvolvimento tecnológico e econômico de São José dos Campos. | 3 |
| 14 |  Alta | Como analista, quero poder acessar os dados e documentações utilizados de forma organizada, para consultar e compreender as informações utilizadas nas análises.  | 3 |

---

## 📅 Sprint(s) Relacionadas
| Sprint | Entregas Principais                          | Status   |
|--------|----------------------------------------------|----------|
| 01     | Coleta, tratamento inicial via Google Colab (Python) e estruturação das primeiras visualizações no Power BI. | Concluído|
| 02     | Refinamento dos dashboards, validação com o cliente (CADI/Secretaria) e consolidação da documentação no GitHub. |  Concluído |
| 03     | Consolidação dos dashboards, validação com o cliente (CADI/Secretaria) e organização das documentações no repositório do GitHub com vídeo com demonstrativo. |  Concluído |

---

## 📊 Critérios de Aceitação 
- Dashboard no Power BI exibe exclusivamente dados já limpos, padronizados e sem valores nulos inconsistentes ou erros.
- Uma visualização dedicada contendo, no mínimo, Razão Social, CNAE Principal / Setor Econômico, Natureza Jurídica e Região/Zona (via faixa de CEP) de São José dos Campos.
- Visualização específicos para distribuição por Sexo e Nível de Escolaridade dos trabalhadores de São José dos Campos.
- O repositório no GitHub possui estrutura de diretórios clara e padronizada. 
  

---

## 📈 Métricas de Validação   
- Entrega Funcional: 5 de 5 User Stories da Sprint 3 concluídas (100% do escopo planejado para a entrega final).

- Confiabilidade dos Dados: Sem divergências críticas entre os arquivos processados nas tabelas e os indicadores apresentados nas visualizações gráficas desenvolvidas através do Power BI.

- Documentação: 100% das fontes públicas, regras de tratamento (CNAE, Natureza Jurídica, faixas de CEP de SJC) e instruções de uso registradas no repositório GitHub do projeto Eunomia. 

---

## 📂 Anexos / Evidências
- Vídeo da solução
- <video src="https://drive.google.com/file/d/1VMM-aIYNDDXhZl-yJJp4dXYkqKndX6Zk/view?usp=sharing" width="100%" height="100%" controls></video>

- Link da solução no [PowerBI](https://app.powerbi.com/view?r=eyJrIjoiNzM5NzZkNDQtNzg4OC00MmQ4LTk2ZjUtMTI5MDllMTlhMDJjIiwidCI6ImVhYmU2NGM1LTY4ZjUtNGE3Ni04MzAxLTk1NzdhNjc5ZTQ0OSIsImMiOjR9).

- Link [Relatório](https://github.com/leianemesquita00/Eunomia-API/blob/main/MVP/Relatorio_API_Eunomia.pdf)
