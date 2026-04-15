# 🤖 Sistema de IA Mentor de Carreira

Aplicação em Python que simula um **sistema multiagente de recomendação de carreira em tecnologia**, composto por entrevista interativa, motor de decisão e geração de plano de estudos personalizado.

---

## 🚀 Visão Geral

O projeto tem como objetivo ajudar usuários a descobrirem a melhor carreira em tecnologia com base em seu perfil, e em seguida gerar um plano inicial de desenvolvimento profissional.

O sistema é dividido em três componentes principais:

* **Agent 1 (Entrevista):** coleta informações do usuário
* **Motor de Decisão:** analisa o perfil e gera recomendações
* **Agent 2 (Planejador):** cria um plano de estudos personalizado

---

## 🧠 Arquitetura do Sistema

### 🔹 Agent 1 — Entrevista

Responsável por conduzir uma entrevista estruturada com 7 perguntas:

* Interesses em tecnologia
* Nível de experiência
* Disponibilidade de estudo
* Preferências de trabalho
* Objetivos profissionais
* Áreas de interesse
* Experiência prévia

As respostas são armazenadas em um dicionário para análise posterior.

---

### 🔹 Motor de Decisão

Implementa um sistema de **pontuação baseado em regras**, avaliando o perfil do usuário para recomendar carreiras.

#### 📊 Carreiras avaliadas:

* Data Analyst
* Desenvolvedor Front-end
* Desenvolvedor Back-end
* DevOps

#### ⚙️ Critérios de pontuação:

* Interesse principal
* Preferência (dados, código, pessoas)
* Tecnologias de interesse (IA, Web, Cloud)

O resultado é um **ranking das 3 carreiras mais compatíveis**.

---

### 🔹 Agent 2 — Planejador de Carreira

Após a escolha do usuário, o sistema gera:

* 🧩 Visão do dia a dia da carreira
* 📅 Roadmap de 90 dias
* 🚀 Sugestão de projeto de portfólio
* 💬 Orientação para entrevistas

O plano é adaptado com base na disponibilidade de tempo do usuário:

* Até 5h/semana → ritmo leve
* 5 a 10h/semana → moderado
* Acima de 10h → intensivo

---

## 🎯 Funcionalidades

* ✅ Entrevista interativa via terminal
* ✅ Sistema de recomendação de carreira
* ✅ Ranking com base em pontuação
* ✅ Geração automática de plano de estudos
* ✅ Arquitetura modular (multiagente)

---

## 🛠️ Tecnologias Utilizadas

* Python (puro)
* Programação orientada a objetos (POO)

---

## ▶️ Como Executar

1. Copie o código para um arquivo `.py`, por exemplo:

```bash
mentor_carreira.py
```

2. Execute no terminal:

```bash
python mentor_carreira.py
```

3. Responda às perguntas no terminal

4. Escolha uma das carreiras sugeridas

5. Receba seu plano personalizado 🎯

---

## 📊 Exemplo de Fluxo

1. Usuário responde à entrevista
2. Sistema analisa o perfil
3. Exibe ranking de carreiras
4. Usuário escolhe uma opção
5. Sistema gera plano completo

---

## 💡 Diferenciais do Projeto

* Arquitetura inspirada em sistemas reais de IA
* Separação clara de responsabilidades
* Lógica explicável (sem “caixa preta”)
* Fácil adaptação para APIs ou interfaces web
* Excelente base para evolução com IA generativa

---

## 📈 Possíveis Evoluções

* Interface web com Streamlit
* Integração com APIs de IA (ex: OpenAI)
* Persistência de dados (SQLite/PostgreSQL)
* Sistema de autenticação
* Recomendação baseada em Machine Learning
* Deploy em nuvem

---

## 👩‍💻 Autor(a)

Projeto desenvolvido por **Camila Silva dos Santos**
Focado em evolução na área de tecnologia, dados e inteligência artificial.

---

## 📄 Licença

Este projeto está sob a licença MIT.

---

## ✨ Considerações Finais

Este projeto demonstra a construção de um sistema completo de recomendação de carreira, utilizando:

* Estrutura modular
* Lógica de decisão
* Interação com o usuário
* Geração de valor prático

> 🚀 Um ótimo ponto de partida para evoluir para sistemas mais avançados com inteligência artificial.

