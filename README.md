🛠️ Sistema de Gerenciamento de Ordens de Serviço (TechOS)

Aplicação para empresas de suporte técnico que precisam organizar e acompanhar ordens de serviço (OS), reduzindo gargalos e melhorando a rastreabilidade.

🎯 Objetivo do Projeto

O TechOS foi desenvolvido para solucionar problemas como falta de organização, dificuldade no acompanhamento dos atendimentos e ausência de histórico.

A aplicação permite:

Abertura e fechamento de ordens;
Atribuição aos técnicos;
Atualização de status;
Acompanhamento das ordens ativas;
Registro do histórico.

O objetivo é centralizar as solicitações e facilitar o controle dos atendimentos.

🚀 Tecnologias Utilizadas
Backend: Node.js, TypeScript e Express;
Frontend: React e Tailwind CSS;
Banco: PostgreSQL e Prisma ORM;
Testes: Jest;
Versionamento: Git e GitHub.
👨‍💻 Solução Tecnológica

O sistema limita a 5 ordens ativas por técnico. Antes de uma nova atribuição, a aplicação verifica a quantidade de ordens em andamento.

async execute({ orderId, technicianId }: AssignOrderRequest) {
  return this.prisma.$transaction(async (tx) => {
    const count = await tx.order.count({
      where: {
        technicianId,
        status: { in: ['IN_PROGRESS', 'PENDING_PARTS'] }
      }
    });

    if (count >= 5) {
      throw new AppError("Técnico já possui 5 ordens ativas.", 400);
    }

    return tx.order.update({
      where: { id: orderId },
      data: { technicianId, status: 'IN_PROGRESS' }
    });
  });
}


A regra fica na camada de serviço, separada das rotas HTTP. A transação agrupa as operações do banco e contribui para a consistência dos dados.

🧠 Aprendizados Consolidados

O projeto permitiu consolidar conhecimentos de engenharia de software:

Banco de dados: PostgreSQL, Prisma e modelagem relacional;
Clean Code e SOLID: separação de responsabilidades;
Tratamento de erros: AppError e middlewares;
Testes: utilização do Jest;
Versionamento: Git e GitHub;
Documentação: registro de objetivos, regras e decisões técnicas.
📖 Glossário
OS: Ordem de Serviço;
ORM: ferramenta de comunicação com o banco;
API RESTful: comunicação entre sistemas via HTTP;
Race Condition: problema causado por operações concorrentes;
Middleware: função executada durante uma requisição.
📌 Conclusão

O TechOS consolidou conhecimentos de desenvolvimento web, banco de dados, testes e organização de código, demonstrando que um projeto de qualidade deve ser funcional, organizado, documentado e compreensível.
