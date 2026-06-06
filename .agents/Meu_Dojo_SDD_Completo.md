# Meu Dojo

## Software Design Document (SDD)

### Versão 1.0

------------------------------------------------------------------------

# 1. Resumo Executivo

Meu Dojo é um sistema desktop desenvolvido para academias de artes
marciais, operando 100% offline, com armazenamento local utilizando
SQLite.

O objetivo é fornecer uma plataforma completa para gestão de:

-   Alunos
-   Modalidades
-   Professores
-   Turmas
-   Presenças
-   Mensalidades
-   Graduações
-   Campeonatos
-   Relatórios
-   Licenciamento

------------------------------------------------------------------------

# 2. Objetivos do Produto

## Problemas Resolvidos

-   Controle manual de alunos
-   Falta de gestão financeira
-   Ausência de histórico de graduações
-   Falta de controle de frequência
-   Dificuldade na emissão de relatórios

## Benefícios

-   Operação offline
-   Baixo custo operacional
-   Simplicidade de uso
-   Segurança dos dados
-   Gestão centralizada

------------------------------------------------------------------------

# 3. Stack Tecnológica

## Frontend

-   React
-   TypeScript
-   Vite
-   TailwindCSS
-   Shadcn/UI
-   React Query
-   React Hook Form
-   Zod

## Backend

-   Tauri v2
-   Rust

## Banco de Dados

-   SQLite

## Relatórios

-   PDF
-   XLSX
-   CSV

------------------------------------------------------------------------

# 4. Arquitetura

## Padrões

-   Clean Architecture
-   Repository Pattern
-   Service Layer
-   Dependency Injection
-   Domain Driven Design (simplificado)

## Fluxo

Frontend → Tauri Commands → Services → Repositories → SQLite

------------------------------------------------------------------------

# 5. Perfis de Usuário

## Desenvolvedor

Permissões:

-   Criar licenças
-   Ativar software
-   Bloquear licenças
-   Backup global
-   Exportação completa
-   Atualizações

## Administrador

Permissões:

-   Gerenciar alunos
-   Gerenciar professores
-   Gerenciar modalidades
-   Gerenciar pagamentos
-   Gerenciar turmas
-   Emitir relatórios

------------------------------------------------------------------------

# 6. Autenticação

## Login

Campos:

-   Email
-   Senha

## Segurança

-   Argon2
-   JWT Local
-   Sessão Persistente
-   Logout Automático

------------------------------------------------------------------------

# 7. Dashboard

## Indicadores

-   Total de alunos
-   Alunos ativos
-   Inadimplentes
-   Receita mensal
-   Receita anual
-   Presenças hoje
-   Modalidade mais popular
-   Professor mais ativo
-   Próximas graduações

## Gráficos

-   Receita por mês
-   Frequência por modalidade
-   Evolução de matrículas
-   Comparativo anual

------------------------------------------------------------------------

# 8. Gestão de Modalidades

Modalidades padrão:

-   Jiu-Jitsu
-   Judô
-   Muay Thai
-   Karatê
-   Taekwondo
-   Boxe
-   MMA
-   Capoeira

Campos:

-   Nome
-   Descrição
-   Cor
-   Status

------------------------------------------------------------------------

# 9. Gestão de Alunos

## Cadastro

Campos:

-   Nome
-   CPF
-   Telefone
-   WhatsApp
-   Email
-   Endereço
-   Data de Nascimento
-   Foto
-   Data de Matrícula
-   Observações

Status:

-   Ativo
-   Inativo
-   Suspenso

------------------------------------------------------------------------

# 10. Modalidades do Aluno

Um aluno pode participar de várias modalidades simultaneamente.

Exemplo:

-   Jiu-Jitsu
-   Muay Thai
-   MMA

------------------------------------------------------------------------

# 11. Graduações

## Cadastro de Faixas

Campos:

-   Modalidade
-   Nome
-   Ordem
-   Tempo mínimo

## Histórico

Registrar:

-   Data
-   Faixa anterior
-   Nova faixa
-   Observações

------------------------------------------------------------------------

# 12. Professores

Campos:

-   Nome
-   Telefone
-   Email
-   Modalidades
-   Graduação
-   Data contratação
-   Status

------------------------------------------------------------------------

# 13. Turmas

Campos:

-   Nome
-   Modalidade
-   Professor
-   Horário
-   Dias da semana
-   Capacidade

------------------------------------------------------------------------

# 14. Controle de Presença

## Métodos

### Manual

Selecionar aluno.

### QR Code

QR exclusivo.

### Matrícula

Código numérico.

## Registro

-   Aluno
-   Modalidade
-   Turma
-   Data
-   Hora

## Regras

Não permitir presença duplicada em menos de 5 minutos.

------------------------------------------------------------------------

# 15. Financeiro

## Planos

### Individual

-   Jiu-Jitsu
-   Muay Thai
-   Judô

### Combinado

-   Jiu-Jitsu + Muay Thai

### Livre

-   Todas as modalidades

------------------------------------------------------------------------

# 16. Mensalidades

Campos:

-   Aluno
-   Plano
-   Modalidade
-   Valor
-   Vencimento
-   Pagamento
-   Forma de pagamento

Status:

-   Pago
-   Pendente
-   Atrasado
-   Cancelado

------------------------------------------------------------------------

# 17. Inadimplência

Regra:

Data Atual \> Vencimento

Resultado:

Status = Atrasado

Alertas no dashboard.

------------------------------------------------------------------------

# 18. Campeonatos

## Cadastro

-   Nome
-   Local
-   Data
-   Modalidade

## Resultados

-   Ouro
-   Prata
-   Bronze
-   Participação

------------------------------------------------------------------------

# 19. Carteirinha

PDF contendo:

-   Foto
-   Nome
-   Modalidade
-   Faixa
-   QR Code

------------------------------------------------------------------------

# 20. Relatórios

## Alunos

-   Ativos
-   Inativos
-   Novos

## Frequência

-   Por aluno
-   Por modalidade
-   Por professor

## Financeiro

-   Receita mensal
-   Receita anual
-   Inadimplentes

## Graduações

-   Próximas trocas

## Campeonatos

-   Medalhas
-   Participações

------------------------------------------------------------------------

# 21. Backup

## Manual

Exportação do banco.

## Automático

-   Diário
-   Semanal
-   Mensal

------------------------------------------------------------------------

# 22. Licenciamento

Campos:

-   Chave
-   Data ativação
-   Expiração
-   Status

Status:

-   Ativa
-   Suspensa
-   Expirada

------------------------------------------------------------------------

# 23. Banco de Dados

## Tabelas

-   users
-   roles
-   students
-   student_modalities
-   martial_arts
-   belts
-   belt_history
-   teachers
-   classes
-   attendance_sessions
-   attendance_records
-   plans
-   payments
-   championships
-   championship_results
-   academy_settings
-   licenses
-   notifications
-   backups

------------------------------------------------------------------------

# 24. Estrutura de Pastas

``` text
src/
 ├── modules
 ├── components
 ├── services
 ├── repositories
 ├── layouts
 ├── hooks
 ├── shared
 └── types
```

------------------------------------------------------------------------

# 25. Requisitos Não Funcionais

## Performance

-   Inicialização \< 3 segundos
-   Consultas \< 500ms

## Segurança

-   Argon2
-   JWT
-   Prepared Statements
-   Validação Zod

## Disponibilidade

-   100% Offline

------------------------------------------------------------------------

# 26. Roadmap

## V1

-   Gestão completa
-   Financeiro
-   Presença
-   Relatórios

## V2

-   Aplicativo Mobile
-   Portal do Aluno
-   WhatsApp

## V3

-   Nuvem Híbrida
-   Multiunidade
-   Business Intelligence

------------------------------------------------------------------------

# 27. Critérios de Aceitação

-   Todos os CRUDs funcionando
-   Backup validado
-   Relatórios exportáveis
-   Licenciamento funcional
-   Testes aprovados
-   Documentação atualizada

------------------------------------------------------------------------

# Fim do Documento
