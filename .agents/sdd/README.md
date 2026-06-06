# Software Design Document (SDD) - Meu Dojo

Este diretório contém o Software Design Document do sistema **Meu Dojo** dividido em arquivos menores para facilitar a leitura, gerenciamento de versões e manutenção.

## Sumário do Projeto

1. **[01. Resumo Executivo](01-resumo_executivo.md)** - Visão geral do produto e escopo de gestão.
2. **[02. Objetivos do Produto](02-objetivos_do_produto.md)** - Problemas resolvidos e benefícios chave do sistema.
3. **[03. Stack Tecnológica](03-stack_tecnologica.md)** - Detalhamento do Frontend, Backend, Banco de Dados e Relatórios.
4. **[04. Arquitetura](04-arquitetura.md)** - Padrões de design de software e fluxo de dados.
5. **[05. Perfis de Usuário](05-perfis_de_usuario.md)** - Permissões de Desenvolvedor e Administrador.
6. **[06. Autenticação](06-autenticacao.md)** - Processo de login e segurança criptográfica local.
7. **[07. Dashboard](07-dashboard.md)** - Indicadores analíticos e gráficos necessários na tela inicial.
8. **[08. Gestão de Modalidades](08-gestao_de_modalidades.md)** - Modalidades padrão e atributos do módulo.
9. **[09. Gestão de Alunos](09-gestao_de_alunos.md)** - Fluxo de cadastro de alunos e status de matrículas.
10. **[10. Modalidades do Aluno](10-modalidades_do_aluno.md)** - Regra de múltiplas modalidades por aluno.
11. **[11. Graduações](11-graduacoes.md)** - Cadastro de faixas e histórico de progresso do aluno.
12. **[12. Professores](12-professores.md)** - Atributos de cadastro e vínculos de graduação dos professores.
13. **[13. Turmas](13-turmas.md)** - Regras para criação e agendamento de turmas.
14. **[14. Controle de Presença](14-controle_de_presenca.md)** - Métodos de check-in (Manual, QR Code, Matrícula) e regras de validação.
15. **[15. Financeiro](15-financeiro.md)** - Definição dos tipos de planos suportados.
16. **[16. Mensalidades](16-mensalidades.md)** - Atributos e status do módulo de mensalidades.
17. **[17. Inadimplência](17-inadimplencia.md)** - Regras automáticas de detecção e alertas de atrasos.
18. **[18. Campeonatos](18-campeonatos.md)** - Gestão de competições e quadro de medalhas.
19. **[19. Carteirinha](19-carteirinha.md)** - Estrutura do PDF de identificação com QR Code.
20. **[20. Relatórios](20-relatorios.md)** - Tipos e formatos de relatórios exportáveis do sistema.
21. **[21. Backup](21-backup.md)** - Políticas e frequência de backup manual e automático.
22. **[22. Licenciamento](22-licenciamento.md)** - Validação de chaves de ativação offline do software.
23. **[23. Banco de Dados](23-banco_de_dados.md)** - Relação de tabelas do esquema SQLite local.
24. **[24. Estrutura de Pastas](24-estrutura_de_pastas.md)** - Arquitetura de arquivos da base de código.
25. **[25. Requisitos Não Funcionais](25-requisitos_nao_funcionais.md)** - Metas de performance, segurança e disponibilidade.
26. **[26. Roadmap](26-roadmap.md)** - Marcos e entregas divididos entre as versões V1, V2 e V3.
27. **[27. Critérios de Aceitação](27-criterios_de_aceitacao.md)** - Lista de condições mínimas para aprovação do software.
