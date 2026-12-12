# 🧪 Garantia de Qualidade (QA) — E-commerce Matos Confecções

Este repositório reúne a documentação completa de **Testes Manuais (QA)**, **Casos de Teste**, **Relatório de Defeitos (Bug Report)** e **Backlog de Melhorias** aplicados ao projeto de e-commerce **Matos Confecções** (segmento de Cama, Mesa e Banho).

* **Responsável / Testador QA:** Leonardo
* **Stack da Aplicação Testada:** Node.js, Express, MySQL e JavaScript
* **Taxa de Aprovação:** 100% (10 de 10 cenários aprovados)


📥 Download da Documentação Completa

A matriz completa de testes, evidências, histórico de revisões e especificações está disponível na planilha oficial abaixo:

👉 **[Baixar Planilha de Testes QA (.xlsx)](./Documentacao_QA_Matos_Confeccoes_Leonardo_v4.xlsx)**

---

## 📊 Resumo da Execução

| Indicador | Resultado | Status |
| :--- | :---: | :---: |
| **Cenários Executados** | 10 / 10 | 🟢 100% Concluído |
| **Cenários Aprovados (OK)** | 10 | 🟢 100% Aprovado |
| **Cenários Reprovados (NOK)** | 0 | ⚪ Nenhum |
| **Defeitos Encontrados e Corrigidos** | 4 / 4 | 🟢 100% Implementado |
| **Melhorias Futuras Mapeadas** | 3 | 🟣 Em Backlog |

---

## 🧪 Escopo dos Cenários Validados (`CT-01` a `CT-10`)

* **Performance & Autenticação (`CT-01`):** Otimização do tempo de resposta no acionamento do botão de login.
* **Gerenciamento de Sessão (`CT-02`):** Limpeza automática dos produtos na cesta ao acionar o logout.
* **Segurança de Dados (`CT-03`):** Armazenamento de senha criptografada (hash) no banco de dados MySQL.
* **Validação de Cadastro (`CT-04`):** Verificação de CPF válido e login por e-mail verificado.
* **Vitrine & Catálogo (`CT-05`):** Carregamento dinâmico de produtos, preços e categorias a partir do MySQL.
* **Regra de Negócio / Estoque (`CT-06`):** Bloqueio de adição de itens acima da quantidade disponível em estoque.
* **Integração Ponta a Ponta (`CT-07`):** Acúmulo de itens na cesta, finalização de compra e baixa automática de estoque no MySQL.
* **Segurança Administrativa (`CT-08`):** Bloqueio de acesso não autorizado em aba anônima e gestão autenticada.
* **Entrada de Dados / Edge Cases (`CT-09`):** Rejeição de valores negativos (`-10`) e estoque zerado no cadastro administrativo.
* **Resiliência & Recuperação de Erro (`CT-10`):** Tratamento amigável quando o servidor Node.js está offline e reconexão automática após reinício.



## 🐞 Defeitos Corrigidos e Implementados (`BUG-01` a `BUG-04`)

1. **`BUG-01` (Alta):** Lentidão crítica no acionamento do botão de login — *Corrigido com otimização assíncrona entre frontend e API.*
2. **`BUG-02` (Média):** Persistência indevida de itens na cesta após logout — *Corrigido com limpeza de estado no encerramento da sessão.*
3. **`BUG-03` (Crítica):** Senha do cliente exposta sem criptografia no banco — *Corrigido com implementação de hash antes da gravação no MySQL.*
4. **`BUG-04` (Alta):** Ausência de validação de CPF e e-mail verificado no login — *Corrigido e implementado no fluxo de cadastro e acesso.*



## 🚀 Roadmap de Melhorias (`A IMPLEMENTAR`)

* **`MEL-01`:** Integração de pagamento via **Cartão de Crédito** no checkout.
* **`MEL-02`:** Integração de pagamento instantâneo via **PIX** (QR Code / Copia e Cola).
* **`MEL-03`:** Cálculo de frete e rastreamento via **Correios** (PAC / SEDEX).
