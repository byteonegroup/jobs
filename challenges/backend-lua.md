# Teste Técnico — Back-End Developer (Lua / MySQL / JavaScript)

Bem-vindo(a) ao desafio técnico da **ByteOne Group**! 
Queremos entender como você organiza lógica, segurança e integração entre sistemas — especialmente em ambientes relacionados a **FiveM**.

---

## 🎯 **Objetivo**
Desenvolver um **sistema simples de registro e consulta de usuários**, simulando a comunicação entre um servidor FiveM (Lua) e um banco de dados (MySQL).

---

## 📋 **Desafio**

1. **Parte 1 — Banco de Dados**
   - Crie uma tabela chamada `users` com os campos:
     - `id` (PRIMARY KEY, auto increment)
     - `identifier` (VARCHAR)
     - `name` (VARCHAR)
     - `money` (INT)
     - `last_login` (DATETIME)

2. **Parte 2 — Servidor (Lua)**
   - Crie um script simples em **Lua** que:
     - Permita registrar um novo jogador no banco (`INSERT`).
     - Liste todos os jogadores registrados (`SELECT * FROM users`).
     - Atualize o campo `last_login` quando o jogador entrar.

3. **Parte 3 — API (JavaScript)**
   - Crie uma **API local (Node.js + Express)** com dois endpoints:
     - `GET /users` → Retorna lista de jogadores.
     - `POST /users` → Adiciona um novo jogador (simulado via JSON).
   - A API pode simular a conexão com o mesmo banco MySQL (pode ser local).

---

## ⚙️ **Requisitos técnicos**
- Uso de **Lua 5.4+** e **MySQL** (MariaDB também é aceito)
- Uso de **JavaScript (Node.js + Express)** para a API
- Código legível e bem documentado
- Organização modular
- Logs de conexão e erro tratados corretamente

---

## 📊 **O que será avaliado**
- Estrutura do código e clareza
- Lógica das funções
- Integração Lua ↔ Banco de Dados
- Boas práticas com MySQL
- Documentação e comentários

---

## 🚀 **Entrega**
- Suba os arquivos (`.lua`, `.js`, `.sql`) no **GitHub** (repositório público)  
- Envie o link do repositório via [Discord](https://discord.gg/Dh42q4FEKX) e, se possível, inclua prints ou exemplos de execução.  

---

> 💡 **Dica:** mantenha o foco em clareza e segurança — imagine que esse código rodará em um servidor de produção.
>
> _ByteOne Group — Tecnologia, Inovação e Comunidade no universo FiveM._
