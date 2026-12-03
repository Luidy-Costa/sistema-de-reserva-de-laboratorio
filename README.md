# ReservaLab

Sistema de reservas de laboratórios do IFCE, campus Boa Viagem. O projeto prevê consulta de horários, solicitação de reservas e acompanhamento das aprovações por professores, alunos, recepção e administração.

## Organização do trabalho

O [quadro do projeto](https://github.com/users/Luidy-Costa/projects/5) reúne as tarefas e os responsáveis. A [issue #7](https://github.com/Luidy-Costa/sistema-de-reserva-de-laboratorio/issues/7) acompanha a configuração inicial da aplicação.

Para facilitar a revisão, use uma branch por tarefa e mantenha cada commit focado em uma mudança que possa ser verificada separadamente.

| Etapa | Exemplo |
| --- | --- |
| Branch a partir da `main` | `feat/7-base-nextjs` |
| Commit com a referência da tarefa | `feat(ui): adiciona componentes de formulário (#7)` |
| Pull request para a `main` | Descreva o que mudou, como testar e o que ficou pendente. Use `Refs #7` para vincular a tarefa. |

Em tarefas compartilhadas, combine a divisão dos arquivos com os demais responsáveis antes de começar.

## Desenvolvimento local

Use Node.js 22 ou superior e npm. Na raiz do projeto, execute `npm ci` e depois `npm run dev`. Abra [localhost:3000](http://localhost:3000). A página inicial exibe o nome do projeto e o campus. Esta etapa dispensa banco de dados e variáveis de ambiente.

| Comando | Resultado esperado |
| --- | --- |
| `npm run typecheck` | Verifica os tipos em TypeScript sem gerar JavaScript. |
| `npm run build` | Compila a aplicação para produção. |
| `npm start` | Inicia a versão compilada após o build. |

O Next.js usa o App Router em `app/`. Os estilos do Tailwind CSS estão em `app/globals.css`. Os componentes Button, Input e Table do [shadcn/ui](https://github.com/shadcn-ui/ui) ficam em `components/ui/`, com a licença original. A função `cn` em `lib/utils.ts` combina classes do Tailwind.
