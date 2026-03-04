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

FireShot - É uma extensão do Chrome e é boa para print da tela inteira.
https://chromewebstore.google.com/detail/take-webpage-screenshots/mcbpblocgmgfnpjjppndjkmgjaogfceg?hl=pt-BR

Lightshot - É para instalar e é bom para prints rápidos de área específica de fácil evidência de pontos específicos.
https://app.prntscr.com/pt-br/index.html

---

### 2.2 Vídeos

Recomendados principalmente para:

- Testes automatizados
- Fluxos E2E
- Bugs intermitentes

Devem permitir reprodução clara do cenário executado.

Jam - É uma extensão do Chrome e é boa para evidência em vídeo.
https://jam.dev/?gad_source=1&gad_campaignid=17205586519&gbraid=0AAAAAoju0xFS2WPq7vBHBeplcV4ZkG7lQ&gclid=CjwKCAiAzZ_NBhAEEiwAMtqKy0GsVPSGXJIGHqo0RBXraL5HJRNVWEYblvKm7z7RbBtSo-xCTnCyIhoCzrsQAvD_BwE

---

### 2.3 Logs

Fundamentais para análise técnica.

Aplicação:

- Testes de integração com API
- Debug de falhas
- Validação de retorno do backend
- Investigação de erros

---

## 3. Padrão de Organização

- Evidências organizadas por Sprint ou Release
- Nomeação padronizada
- Armazenamento em repositório compartilhado
- Controle de versão quando aplicável
