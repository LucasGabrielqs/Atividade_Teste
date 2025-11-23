# Relatório de Planejamento de Testes Funcionais

---

## 🎯 Objetivo da Atividade

Aplicar técnicas de **Particionamento em Classes de Equivalência** e **Análise de Valor Limite** para desenvolver testes funcionais automatizados usando pytest no Sistema PEI.

---

## 📊 Funcionalidades Testadas

### Funcionalidade 1: Campo de faltas

**Descrição**: O campo guarda as faltas do aluno de acordo com cada bimestre (absences1, absences2, ate o quarto)

**Módulo**: `[nome do módulo]`

#### Classes de Equivalência Identificadas

| ID  | Descrição da Partição | Válida/Inválida | Valores de Exemplo |
|-----|----------------------|-----------------|-------------------|
| CE1 | Não aceita valores abaixo do limite         | [Inválida] | -1    |
| CE1 | Não aceita valores negativos         | [Inválida] | -10   |
| CE2 | Aceita faltas no limite mínimo, zero          | [Válida] | zero/0      |
| CE3 | Aceita faltas acima do limite                 | [Válida]            | Um/1             |
| CE3 | Aceita valores positivos               | [Válida]            | dez/10           |

#### Valores Limite Identificados

| Campo/Limite | Valores Testados | Justificativa |
|--------------|------------------|---------------|
| absences1      | -10,-1,0,1,10       | Definido limite como zero, testamos valores acima e abaixo, sendo que acima, os positivos, são os válidos e negativos, abaixo, são inválidos |


#### Casos de Teste Implementados

| ID   | Nome do Teste | Critério | Entrada | Saída Esperada | Status |
|------|---------------|----------|---------|----------------|--------|
| TC01 | test_absences_valid_zero(self, user)      | CE2    | 0 | Faltas aceitas   | ✅ |
| TC02 | test_absences_valid_one      | CE3    | 1 | Faltas aceitas   | ✅ |
| TC03 |  test_absences_valid_positive_value    | CE2    | 10 | Faltas aceitas   | ✅ |
| TC04 | test_absences_invalid_negative      | CE1    | -1 | ValidationError   | ✅ |
| TC05 | test_absences_invalid_negative_value      | CE1    | -10 | ValidationError   | ✅ |

---

### Funcionalidade 2: Adicionar aluno 

**Descrição**: Permite adicionar um aluno, desde que ele exista, a oferta esteja aberta e o aluno já não esteja matriculado.

**Módulo**: `[nome do módulo]`

**Método/Função Testada**: `add_student`

#### Classes de Equivalência Identificadas

| ID  | Descrição da Partição | Válida/Inválida | Valores de Exemplo |
|-----|----------------------|-----------------|-------------------|
| CE1 | Oferta aberta e aluno novo        | [Válida] | student, open_offer   |
| CE2 | Oferta fechada       | [Inválida] | clode_offer   |
| CE3 | Oferta aberta e aluno já Matriculado         | [Inválida] | student, open_offer     |


#### Casos de Teste Implementados

| ID   | Nome do Teste | Critério | Entrada | Saída Esperada | Status |
|------|---------------|----------|---------|----------------|--------|
| TC01 | test_add_student_to_open_offer_success    | CE1   | open_offer, user | Matrícula criada | ✅ |
| TC02 | test_add_student_to_closed_offer_fails     | CE2   | closed_offer, user | ValidationError | ✅ |
| TC03 |   test_add_duplicate_student_fails    | CE3    | open_offer, user | ValidationError   | ✅ |
| TC04 | test_add_student_creates_enrollment_with_correct_data      | CE1    | open_offer, user| created_by, updated_by corretos | ✅ |

---

### Funcionalidade 3: Remover aluno 

**Descrição**: Permite remover um aluno, desde que ele exista, e ele esteja matriculado.

**Módulo**: `[nome do módulo]`

**Método/Função Testada**: `remove_student`

#### Classes de Equivalência Identificadas

| ID  | Descrição da Partição | Válida/Inválida | Valores de Exemplo |
|-----|----------------------|-----------------|-------------------|
| CE1 | Matriculado na oferta       | [Válida] | student, open_offer   |
| CE2 | Nao matriculado      | [Inválida] | student   |
| CE3 | Com PEI associado     | [Válida] | student, open_offer     |


#### Casos de Teste Implementados

| ID   | Nome do Teste | Critério | Entrada | Saída Esperada | Status |
|------|---------------|----------|---------|----------------|--------|
| TC01 | test_remove_student_success  | CE1   | open_offer, user | Matrícula deletada | ✅ |
| TC02 | test_remove_nonexistent_student_fails  | CE2   | open_offer | ValidationError | ❌ |
| TC03 | test_remove_student_deletes_associated_pei    | CE3    | open_offer, user | Remove enrollment E deleta PEI associado   | ❌ |

### Funcionalidade 4: Pei Status 

**Descrição**: Atualização automática de status do PEI

**Módulo**: `[nome do módulo]`

**Método/Função Testada**: `remove_student`

#### Classes de Equivalência Identificadas

| ID  | Descrição              | Campos | Status Esperado | Válida? |
|-----|------------------------|--------|-----------------|---------|
| CE1 | Nenhum campo           | 0      | NOT_START       | Válida  |
| CE2 | Início (1 campo)       | 1      | IN_PROGRESS     | Válida  |
| CE3 | Meio (2-3 campos)      | 2-3    | IN_PROGRESS     | Válida  |
| CE4 | Quase completo         | 4      | IN_PROGRESS     | Válida  |
| CE5 | Todos os campos        | 5      | FEEDBACK        | Válida  |
| CE6 | Status manual          | N/A    | COMPLETED       | Válida  |


#### Casos de Teste Implementados

| ID   | Nome do Teste | Critério | Entrada | Saída Esperada | Status |
|------|---------------|----------|---------|----------------|--------|
| TC01 | test_status_not_started_zero_fields  | CE1   | enrollment, teacher |status == NOT_START | ✅ |
| TC02 | test_status_in_progress_one_field  | CE2   | enrollment, teacher | status == IN_PROGRESS | ❌ |
| TC03 | test_status_in_progress_two_fields    | CE3    | enrollment, teacher | status == IN_PROGRESS | ❌ |
| TC04 | test_status_in_progress_three_fields  | CE3   | enrollment, teacher | status == IN_PROGRESS | ❌ |
| TC05 | test_status_in_progress_four_fields  | CE4   | enrollment, teacher | status == IN_PROGRESS | ❌ |
| TC06 | test_status_feedback_all_fields    | CE5    | enrollment, teacher | status == IN_PROGRESS | ❌ |
| TC07 | test_status_completed_does_not_change    | CE6    | enrollment, teacher | status permanece COMPLETED| ✅ |


## 💻 Implementação

### Tecnologias Utilizadas

- **Framework de Teste**: pytest
- **Extensão Django**: pytest-django
- **Factories**: Factory Boy
- **Banco de Dados**: SQLite (teste)

### Estrutura dos Testes

```
tests_templates/
├── test_00_exemplo_completo.py (exemplo de referência)
├── test_01_enrollment_validation.py (validação de matrículas)
├── test_02_offer_management.py (gestão de ofertas)
└── test_03_pei_status.py (status do PEI)
```

---

## 📈 Resultados da Execução

### Resumo Geral

**Total de Testes**: 21

**Passaram**: 12 ✅

**Falharam**: 7 ❌

**Cobertura de Código**: XX%

### Cobertura de Testes

**Cenários válidos testados**: X

**Cenários inválidos testados**: Y

**Cenários não testados** _(se houver)_:

- [Cenário 1 - Justificativa]
- [Cenário 2 - Justificativa]

### Bugs/Problemas Encontrados

_Liste quaisquer bugs ou comportamentos inesperados que vocês encontraram durante os testes:_

1. **[Descrição do problema]**
   - Teste que encontrou: `test_xxx`
   - Comportamento esperado: ...
   - Comportamento observado: ...

---

## ✅ Checklist de Entrega

- [X] Todos os arquivos de teste implementados
- [X] Relatório completo preenchido
- [ ] Screenshots dos testes executando
- [ ] Documentação de cada teste (docstrings)
- [X] Tabelas de CE e VL preenchidas
- [X] Análise crítica realizada
- [X] Código comentado quando necessário

---

**Assinaturas:**

_Integrante 1:_ Karen da Silva Dantas Nobre

_Integrante 2:_ Lucas Gabriel de Queiroz Souza
