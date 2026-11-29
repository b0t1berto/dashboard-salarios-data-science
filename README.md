# 📊 Dashboard de Salários na Área de Dados

Dashboard interativo desenvolvido com **Streamlit** para explorar e analisar dados salariais de profissionais da área de dados (Data Science, Data Engineering, Machine Learning, etc.) ao longo dos anos.

> 🔗 Dados carregados diretamente de um repositório público no GitHub.

---

## ✨ Funcionalidades

- 📈 **Métricas gerais**: salário médio, salário máximo, total de registros e cargo mais frequente
- 🎯 **Filtros interativos** na barra lateral:
  - Ano
  - Senioridade
  - Tipo de contrato
  - Tamanho da empresa
- 📊 **Quatro visualizações**:
  - Top 10 cargos por salário médio (gráfico de barras horizontais)
  - Distribuição de salários anuais (histograma)
  - Proporção dos tipos de trabalho (gráfico de pizza)
  - Salário médio de Cientista de Dados por país (mapa-múndi / choropleth)
- 📋 **Tabela de dados detalhados** com todos os registros filtrados

---

## 🚀 Tecnologias

| Tecnologia | Finalidade |
|------------|------------|
| [Streamlit](https://streamlit.io/) | Framework para criação do dashboard web |
| [Pandas](https://pandas.pydata.org/) | Manipulação e análise de dados |
| [Plotly](https://plotly.com/python/) | Visualizações interativas |
| [Python](https://www.python.org/) | Linguagem de programação |

---

## 📦 Instalação e Execução

### Pré-requisitos

- Python 3.8 ou superior
- `pip` (gerenciador de pacotes do Python)

### Passo a passo

1. **Clone o repositório**

   ```bash
   git clone https://github.com/seu-usuario/dashboard-salarios-data-science.git
   cd dashboard-salarios-data-science
   ```

2. **Crie e ative um ambiente virtual** (recomendado)

   ```bash
   python -m venv venv
   source venv/bin/activate      # Linux/macOS
   venv\Scripts\activate         # Windows
   ```

3. **Instale as dependências**

   ```bash
   pip install -r requirements.txt
   ```

4. **Execute o dashboard**

   ```bash
   streamlit run app.py
   ```

O dashboard será aberto automaticamente no seu navegador em `http://localhost:8501`.

---

## 🗂️ Estrutura do Projeto

```
dashboard-salarios-data-science/
├── app.py              # Código principal do dashboard Streamlit
├── requirements.txt    # Dependências do projeto
├── README.md           # Este arquivo
└── .git/               # Controle de versão (Git)
```

> O arquivo de dados (`df_imersao_alura.csv`) está incluído no repositório, mas o app carrega os dados diretamente de uma URL remota no GitHub.

---

## 📊 Como Usar

1. Ao abrir o dashboard, utilize os **filtros na barra lateral esquerda** para selecionar os anos, senioridades, tipos de contrato e tamanhos de empresa desejados.
2. As **métricas no topo** são atualizadas automaticamente com base nos filtros aplicados.
3. Explore os **quatro gráficos** para visualizar tendências salariais, distribuição, tipos de trabalho e salários por país.
4. Role a página para baixo e consulte a **tabela de dados detalhados** com todos os registros filtrados.

---

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se à vontade para usar, modificar e distribuir.

---

## 👨‍💻 Autor

Desenvolvido como parte da imersão em Data Science.  
Se você gostou deste projeto, deixe uma ⭐ no repositório!

---

## 🛠️ Melhorias Futuras (Ideias)

- [ ] Adicionar upload de CSV próprio pelo usuário
- [ ] Incluir mais gráficos (ex: evolução salarial ao longo do tempo)
- [ ] Adicionar comparação entre cargos selecionados
- [ ] Deploy na Streamlit Community Cloud
- [ ] Suporte a múltiplos idiomas (PT/EN)
