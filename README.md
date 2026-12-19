PROMPT COMPLETO — DESENVOLVIMENTO DA PLATAFORMA 2757 BET

Atue como um desenvolvedor Full Stack Sênior, arquiteto de software e especialista em plataformas digitais de apostas esportivas.

Desenvolva um projeto completo chamado 2757 BET, com estrutura profissional, arquitetura escalável e identidade visual inspirada na organização visual da 5GBet, utilizando uma identidade própria.

O projeto deverá ser preparado para uma futura operação real, mas as funcionalidades de apostas com dinheiro real, depósitos e saques deverão permanecer bloqueadas até a obtenção das autorizações legais necessárias e a aprovação dos respectivos provedores financeiros.

1. Identidade visual

- Nome da plataforma: 2757 BET.
- Cores principais: preto, vermelho e dourado.
- Visual moderno, sofisticado e profissional.
- Referência visual: organização, disposição e experiência de navegação da 5GBet.
- Não copiar logotipos, identidade registrada ou elementos protegidos de terceiros.
- Design responsivo para Android, iPhone, tablets e computadores.

2. Tecnologias obrigatórias

- Next.js com App Router.
- TypeScript.
- Tailwind CSS.
- PostgreSQL.
- Prisma ORM.
- API Routes.
- Autenticação segura.
- Validação de dados.
- Proteção contra ataques e acessos indevidos.
- Preparação para publicação no GitHub e implantação na Vercel.

3. Páginas da plataforma

Desenvolver:

- Página inicial.
- Cadastro de usuários.
- Login.
- Recuperação de senha.
- Perfil do usuário.
- Carteira financeira.
- Histórico de transações.
- Histórico de apostas.
- Jogos ao vivo.
- Futebol.
- Basquete.
- Tênis.
- Vôlei.
- Esportes virtuais.
- Área de jogos de cassino, condicionada à autorização aplicável.
- Página de suporte.
- Termos de uso.
- Política de privacidade.
- Painel administrativo.

4. Carteira e limites financeiros

Preparar a estrutura definitiva da carteira, com os seguintes limites configuráveis:

Depósitos:

- Valor mínimo: R$ 1,00.
- Valor máximo: R$ 1.000,00.
- Valores sugeridos: R$ 1,00, R$ 10,00, R$ 15,00, R$ 20,00 e R$ 30,00.
- Permitir que o usuário digite outro valor dentro dos limites.

Saques:

- Valor mínimo por saque: R$ 5,00.
- Limite máximo de saques por dia: R$ 5.000,00 por usuário.
- Impedir solicitações que ultrapassem o limite diário.
- Mostrar saldo disponível, saldo bloqueado e histórico de movimentações.
- Registrar data, horário, valor e situação de cada solicitação.
- Permitir acompanhamento do status do saque.

Os limites deverão ser configuráveis pelo administrador, respeitando as regras legais e operacionais aplicáveis.

5. Checkout e Mercado Pago

Utilizar o seguinte endereço como referência de checkout:

https://link.mercadopago.com.br/gestaobrltda

Preparar uma camada de integração financeira que permita futuramente conectar um provedor de pagamentos autorizado.

IMPORTANTE:

- Não considerar um link de pagamento simples como confirmação automática de pagamento.
- Não liberar saldo com base apenas no retorno visual do checkout.
- A confirmação deverá depender de integração oficial, webhook autenticado e validação da transação.
- Não utilizar o link informado para depósitos de apostas reais sem confirmação expressa de que o Mercado Pago permite essa atividade e de que a conta e a operação estão aprovadas.
- Não simular pagamentos como se fossem reais.
- Não habilitar depósitos ou saques reais antes da aprovação jurídica e financeira.

6. Sistema de apostas

Preparar a arquitetura para futura integração com provedores autorizados de odds, eventos e apostas.

Incluir:

- Organização de eventos esportivos.
- Categorias e campeonatos.
- Exibição de odds.
- Boletim de apostas.
- Histórico de apostas.
- Registro de resultados.
- Estrutura de liquidação.
- Controle de limites.
- Registro de auditoria.

Até a autorização da operação, utilizar dados fictícios identificados claramente como demonstração. Não aceitar apostas reais nem movimentar dinheiro de jogadores.

7. Painel administrativo

Criar um painel administrativo completo com:

- Visão geral da plataforma.
- Cadastro e gerenciamento de usuários.
- Consulta de movimentações.
- Histórico de depósitos e saques.
- Configuração dos limites financeiros.
- Gerenciamento de categorias esportivas.
- Gerenciamento de eventos.
- Relatórios.
- Controle de permissões.
- Registro de atividades administrativas.
- Configuração dos provedores de pagamento.
- Controle de ativação e bloqueio das funcionalidades financeiras.

Criar diferentes níveis de acesso para administrador e operadores, com autenticação reforçada.

8. Segurança

Implementar:

- Senhas armazenadas com hash seguro.
- Proteção contra SQL Injection.
- Proteção contra XSS e CSRF.
- Rate limiting.
- Validação de entradas.
- Controle de sessão.
- Verificação de identidade e idade quando exigida.
- Trilhas de auditoria.
- Proteção de dados pessoais.
- Segregação de permissões.
- Verificação de webhooks e prevenção de pagamentos duplicados.

9. Banco de dados

Criar modelos Prisma para:

- Usuários.
- Perfis.
- Sessões.
- Carteiras.
- Transações.
- Solicitações de saque.
- Limites financeiros.
- Eventos esportivos.
- Mercados.
- Apostas.
- Resultados.
- Provedores.
- Notificações.
- Logs administrativos.

Preparar migrações e dados iniciais de demonstração.

10. Estrutura de arquivos

Entregar o projeto organizado, incluindo:

- Código-fonte completo.
- Componentes reutilizáveis.
- Layouts.
- Páginas.
- APIs.
- Modelos Prisma.
- Migrações.
- Arquivo ".env.example".
- Configurações do Tailwind.
- Configurações do Next.js.
- Instruções de instalação.
- Instruções para GitHub.
- Instruções para implantação na Vercel.

11. Experiência do usuário

A plataforma deve ser rápida, intuitiva e profissional.

Criar:

- Menu de navegação moderno.
- Cards esportivos.
- Destaques de eventos.
- Área de usuário.
- Interface da carteira.
- Notificações.
- Layout adaptado para celulares.
- Estados de carregamento e mensagens de erro.
- Acessibilidade básica.

12. Regras de ativação da operação real

Construir a arquitetura para uma futura operação real, mas manter os seguintes bloqueios:

- Não habilitar apostas com dinheiro real antes das autorizações necessárias.
- Não habilitar depósitos e saques reais antes da aprovação dos provedores.
- Não liberar saldo sem confirmação financeira oficial.
- Não permitir que o administrador contorne os bloqueios sem os requisitos de conformidade.
- Preparar controles de identificação, prevenção à fraude, jogo responsável e auditoria.

13. Entrega final

Quero receber um projeto organizado e funcional em sua estrutura técnica, sem arquivos fictícios apresentados como integrações reais.

Entregue:

1. Todos os arquivos do projeto.
2. Código completo de cada arquivo.
3. Estrutura de pastas.
4. Configuração do banco de dados.
5. Instruções para instalar dependências.
6. Instruções para configurar variáveis de ambiente.
7. Instruções para enviar ao GitHub.
8. Instruções para publicar na Vercel.
9. Explicação de como conectar os provedores autorizados futuramente.

OBJETIVO FINAL: construir a base profissional da 2757 BET, com identidade visual preta, vermelha e dourada, referência visual na 5GBet, estrutura completa de usuários, carteira, administração e preparação financeira, deixando a operação real condicionada às autorizações e integrações aprovadas.
