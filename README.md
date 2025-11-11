<div align="center">

# Desafio Técnico — Disrupty

Construção de uma api Rest básica de pagamento com cálculo de taxas, comissões, afiliação e coprodução.

</div>

---

## 🎯 Objetivo Geral

Desenvolver uma API RESTful que:

- Simule a existência de um único produto com um produtor, um coprodutor e afiliado já definidos, apenas para fins de teste do fluxo.
- Receba dados de vendas nacionais e internacionais;
- Calcule taxas e comissões conforme regras de negócio;
- Registre repasses para produtores, afiliados, coprodutores e plataforma;
- Atualize saldos individuais conforme cada transação.

---

## 🧱 Funcionalidades Obrigatórias

### 1. Cadastro e autenticação de usuário
- Criação;
- Perfis distintos: produtor, afiliado, coprodutor e plataforma.

### 2. Sistema de taxas
- Taxas configuráveis via banco de dados;

### 3. Afiliação e coprodução
- Configuração de percentuais de comissão entre:
  - Produtor;
  - Afiliado;
  - Coprodutor;
  - Plataforma (também pode reter comissão).

### 4. Sistema de balances
- Tabela de saldo por usuário;
- Toda transação atualiza os saldos conforme os repasses.

### 5. Pagamento de venda
- Rota `POST /payment`;
- Recebe valor, país, participantes;
- Simula aprovação imediata (não integrar adquirentes reais);
- Calcula taxas por país;
- Aplica comissões para cada participante;
- Atualiza transações e saldos.

### 6. Boas práticas de segurança (LGPD + PCI)
- Armazenamento seguro de dados sensíveis (hash/criptografia);
- Não persistir dados de cartão ou pessoais sem tratamento adequado;
- Controle de acesso conforme papel do usuário.

---

## 🛠️ Tecnologias Esperadas

Você pode utilizar:
- **Node.js** (com ou sem TypeScript);
- **Express** ou **NestJS** (preferência);
- **PostgreSQL**;
- **Prisma** (opcional).

Extras valorizados:
- Docker;
- Testes unitários e de integração;
- Documentação (Swagger ou similar).

---

## 📦 Entrega

1. Suba o código em um repositório público no GitHub.
2. Inclua um README com:
   - Instruções para rodar o backend;
   - Scripts de inicialização e migração de banco;
   - Explicação das regras de negócio implementadas.

---

## ✅ Critérios de Avaliação

- Organização e clareza do código;
- Arquitetura e boas práticas;
- Segurança no armazenamento de dados;
- Correção nas regras de taxas e comissões;
- Uso eficiente do banco de dados;
- Clareza da documentação.

---

## 🤝 Dúvidas?

Abra uma issue no repositório ou entre em contato. Boa sorte!

> “Software bom é aquele que lida bem com complexidade sem se tornar confuso.”
