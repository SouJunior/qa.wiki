# Ferramentas

## 1. Objetivo

Definir padrões para coleta e armazenamento de evidências durante a execução dos testes, garantindo rastreabilidade e transparência.

---

## 2. Evidências de Teste

### 2.1 Prints de Tela

Utilizados para:

- Registro de defeitos
- Validação de interface
- Comprovação de execução de cenários

Devem conter:
- Data
- Ambiente
- Identificação do cenário

---

### 2.2 Vídeos

Recomendados principalmente para:

- Testes automatizados
- Fluxos E2E
- Bugs intermitentes

Devem permitir reprodução clara do cenário executado.

---

### 2.3 Logs

Fundamentais para análise técnica.

Aplicação:

- Testes de integração com API
- Debug de falhas
- Validação de retorno backend
- Investigação de erros

---

## 3. Padrão de Organização

- Evidências organizadas por Sprint ou Release
- Nomeação padronizada
- Armazenamento em repositório compartilhado
- Controle de versão quando aplicável
