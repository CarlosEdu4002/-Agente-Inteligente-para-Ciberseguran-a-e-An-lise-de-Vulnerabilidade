# -Agente-Inteligente-para-Cibersegurança e Analise de Vulnerabilidade
Repositiorio com intuito de documentar a utilização do Hermes aplicado a cybersegurança, agente capaz de ser treinado a fim de mitigar e identificar vulnerabilidades em códigos e aplicações, alem de otimizar pentests



# Mitigação de SQL Injection no login

## Objetivo

Registrar a análise e a correção feitas no exemplo de autenticação em `agent/app.py`, como demonstração de uso de IA para identificar, corrigir e testar uma vulnerabilidade.

## Situação identificada

A função `fazer_login` construía a consulta SQL interpolando diretamente `usuario` e `senha` em uma f-string. Como esses valores podem vir de entradas do usuário, a consulta poderia interpretar parte dos dados como sintaxe SQL, em vez de tratá-los como valores comuns.

Em uma aplicação real, o impacto dependeria do restante do sistema: a vulnerabilidade poderia permitir contornar a autenticação e, se outras rotas confiassem nesse resultado, alcançar dados ou operações disponíveis à conta. O trecho analisado, isoladamente, apenas retorna uma mensagem de acesso permitido ou negado; ele não demonstra que dados de clientes são diretamente exibidos.

## Alterações realizadas

### 1. Consulta parametrizada

A consulta agora usa marcadores `?` e envia os valores separadamente:

```python
cursor.execute(
    "SELECT 1 FROM usuarios WHERE username = ? AND password = ?",
    (usuario, senha),
)
```

O SQLite trata os valores da tupla como dados, não como parte do comando SQL. Isso mitiga a injeção causada pela concatenação dos campos de login.

### 2. Menor quantidade de dados consultados

A consulta usa `SELECT 1` em vez de `SELECT *`, pois a função só precisa saber se encontrou um registro. Assim, não carrega as demais colunas do usuário sem necessidade.

### 3. Fechamento garantido da conexão

A consulta foi colocada em um bloco `try/finally`. A conexão é fechada mesmo se ocorrer uma exceção durante a operação com o banco.

### 4. Banco configurável para testes

A função aceita o parâmetro opcional `banco`, mantendo `banco_de_dados.db` como padrão. Isso permite que os testes usem um banco temporário e isolado, sem depender dos dados reais.

### 5. Testes automatizados

Foi criado `tests/test_app.py` com dois casos:

- Credenciais válidas contendo aspas são aceitas como valores literais.
- Uma senha incorreta é recusada.

Foi adicionado `agent/__init__.py` para que o módulo possa ser importado de forma explícita nos testes.

## Verificação

Comando executado:

```text
python -m unittest tests.test_app -v
```

Resultado: 2 testes executados e aprovados. Também foi feita a compilação dos arquivos Python com `py_compile` durante a verificação.

Os testes usam um banco SQLite temporário. Eles validam o comportamento da função, mas não substituem uma revisão de segurança da aplicação completa nem testes no ambiente de produção.

## Limitações e próximos passos

- Esta correção trata a construção insegura da consulta SQL. Ela não implementa armazenamento ou verificação de senhas com hash.
- O código ainda compara o valor recebido com a coluna `password`. Antes de usar em uma loja real, confirme como as senhas são armazenadas e planeje uma migração para hashes de senha apropriados, com verificação segura.
- Revise os demais pontos de entrada que consultam o banco; a mesma regra de parametrização deve ser aplicada a todas as consultas com dados externos.
- Revise também autenticação, autorização, limitação de tentativas, sessões, permissões do processo no servidor, backups e tratamento de incidentes.
- A alteração foi feita localmente. Não houve implantação nem validação contra um banco de produção.

## Resumo

A falha principal era a mistura entre dados de login e texto SQL. A correção separa esses elementos usando parâmetros, reduz os dados selecionados e garante o fechamento da conexão. Os testes confirmaram os casos básicos definidos, mas o exemplo ainda não deve ser tratado como um sistema de autenticação completo para produção.
