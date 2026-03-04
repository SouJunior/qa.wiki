# Checklist de Testes

## 1. Objetivo

Garantir padronização na validação de funcionalidades antes da liberação para homologação ou produção.

---

## 2. Teste Estático (Front-End)

- Validação visual conforme protótipo
- Responsividade
- Validação de campos obrigatórios
- Máscaras e formatação
- Mensagens de erro adequadas
- Validação de regras de negócio visíveis

---

## 3. Integração com API

- Validação de status code
- Estrutura do contrato JSON
- Consistência de dados
- Tratamento de erros
- Timeout e comportamento em falhas
- Persistência correta em banco de dados

---

## 4. Teste Funcional

- Fluxo principal validado
- Fluxos alternativos executados
- Cenários negativos testados
- Critérios de aceite atendidos
- Regressão validada
- Evidências anexadas

---

## 5. Critério de Saída

A funcionalidade somente poderá ser considerada apta para liberação quando:

- Todos os testes críticos estiverem aprovados
- Não houver defeitos bloqueadores
- Evidências estiverem devidamente registradas
