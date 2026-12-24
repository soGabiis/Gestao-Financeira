# 💰 Gestão Financeira

Aplicativo de controle financeiro pessoal para computador, desenvolvido com **Python (Flask)** no backend e **HTML, CSS, Bootstrap, JavaScript e JSON** no frontend. A ferramenta permite gerenciar **ganhos, gastos e investimentos**, com visualização gráfica, alertas e integração de cotações via **API Alpha Vantage**.

## 📌 Funcionalidades

* ✅ Cadastro, listagem, edição e remoção de:

  * **Ganhos fixos e variáveis**

  * **Gastos por categoria**

  * **Investimentos com cotação atualizada**

* ✅ Armazenamento local dos dados em `JSON`

* ✅ Interface responsiva com **Bootstrap 5**

* ✅ Integração com a **API Alpha Vantage** para consulta de ações e FIIs

* ✅ Cálculo automático do saldo por período

* ✅ Gráficos intuitivos com filtros de período

* ✅ Alertas e dicas personalizadas (ex.: *"Você gastou mais do que ganhou este mês"*)

* ✅ Conteúdos educativos sobre investimentos de longo prazo

## 📊 Páginas

| Página | Descrição | 
| ----- | ----- | 
| `index.html` | Cards com resumo financeiro (ganhos, gastos, saldo e investimentos) | 
| `gastos.html` | Cadastro, listagem, edição e remoção de gastos | 
| `ganhos.html` | Cadastro, listagem, edição e remoção de ganhos | 
| `investimentos.html` | Gerenciamento de ações e FIIs com valores atualizados e apoio educativo | 
| `saldo.html` | Gráficos, filtros de período, alertas e dicas personalizadas | 

## 🚧 Funcionalidades futuras

* \[ \] Gráfico de **barras comparando últimos 6 meses**

* \[ \] **Simulador de juros compostos**

* \[ \] Sistema de **login e cadastro de usuário**

* \[ \] Migração para banco de dados (SQLite, PostgreSQL etc.)

* \[ \] Dark Mode

* \[ \] Proxy no backend Flask (`.env`) para ocultar a chave da API Alpha Vantage

## 🔧 Tecnologias Utilizadas

* **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5

* **Backend**: Python 3, Flask

* **Persistência**: JSON local (`data/dados.json`)

* **Gráficos**: Chart.js

* **API**: [Alpha Vantage](https://www.alphavantage.co/)

## 📦 Como executar o projeto localmente

1. **Clone o repositório**

```
git clone https://github.com/soGabiis/Gestao-Financeira.git
cd Gestao-Financeira

```

2. **Crie e ative um ambiente virtual (opcional)**

```
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

```

3. **Instale as dependências**

```
pip install -r requirements.txt

```

4. **Configure sua chave da API Alpha Vantage**

* No arquivo `static/js/cotacao.js`, substitua `YOUR_API_KEY` pela sua chave pessoal gratuita disponível em <https://www.alphavantage.co/>.

* Certifique-se de que o arquivo `data/dados.json` existe com uma estrutura inicial válida.

5. **Execute a aplicação**

```
python app.py

```

6. Acesse no navegador: `http://localhost:5000`

## 🎬 Tutorial em vídeo

Assista ao vídeo demonstrativo mostrando como baixar, instalar e utilizar o aplicativo:

👉 [Assistir no YouTube](https://www.youtube.com/watch?v=zhRK0Fvqg5w)

No vídeo você vai ver:

- Como baixar o projeto do GitHub
- Como instalar as dependências e executar localmente
- Cadastro de ganhos e gastos
- Gráficos de saldo, alertas e dicas
- Página de investimentos com cotação atualizada

## 📁 Estrutura do projeto

```
gestao-financeira/
├── app.py
├── requirements.txt
├── data/
│   └── dados.json
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── main.js
│       ├── investimentos.js
│       └── cotacao.js
├── templates/
│   ├── index.html
│   ├── ganhos.html
│   ├── gastos.html
│   ├── investimentos.html
│   └── saldo.html

```

## 🧠 Créditos

Projeto desenvolvido por Gabriel Souza como parte de um projeto de estudos e portfólio pessoal.
