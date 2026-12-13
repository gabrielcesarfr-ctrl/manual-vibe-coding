# AGENTS.md — Modelo enxuto para desenvolvimento assistido por IA

Adapte ao repositório. Preserve regras existentes válidas e requisitos específicos de segurança, arquitetura, testes e publicação.

## Escopo e contexto
- Consulte as instruções aplicáveis e confirme a revisão. Reutilize conteúdo atualizado; releia quando necessário.
- Localize arquivos, símbolos e dependências antes de ler grandes volumes. Consulte documentação complementar conforme a tarefa; não exija leitura integral do repositório.
- Quando útil, use scripts determinísticos para filtrar, contar, deduplicar e resumir dados e logs; preserve originais, erros relevantes e possibilidade de ampliar a análise.
- Prefira ferramentas diretas autorizadas (terminal, APIs, conectores) quando igualmente eficazes. Use navegador para necessidades visuais ou operações que exijam interface.

## Execução e qualidade
- Dimensione planejamento, alterações e testes ao risco. Preserve comportamentos aprovados e evite mudanças fora do escopo.
- Reaproveite resultados válidos; agrupe operações independentes quando seguro. Aguarde processos com mecanismos de espera adequados, sem polling excessivo.
- Após duas tentativas malsucedidas pela mesma abordagem, diagnostique antes de repetir; mude de estratégia se não houver progresso. Não imponha limite absoluto de tentativas.
- Corrija a causa de falhas; acrescente testes de regressão quando viável. Registre lições recorrentes úteis sem acumular regras redundantes.
- Use verificações rápidas primeiro quando vantajoso; confirme que testes obrigatórios realmente rodaram. Não enfraqueça testes nem proteções para economizar recursos.
- Priorize validações intermediárias locais quando equivalentes e seguras. Preserve verificações obrigatórias de integração e publicação; evite pushes redundantes sem comprometer backups.
- Vincule o aceite à revisão testada; reutilize validações somente com equivalência demonstrada. Não faça merge, deploy ou operações sensíveis fora da autorização.

## Continuidade
- Em tarefas extensas ou interrompidas, mantenha registro conciso de estado, revisão, decisões, testes, impedimentos e próximos passos em local apropriado.
- Informe alterações, evidências, limitações e pendências de forma objetiva.

## Referências específicas do projeto
- Arquitetura: [caminho; consultar quando afetar arquitetura].
- Dados e segurança: [caminho; consultar quando afetar dados ou segurança].
- Testes e CI: [comandos rápidos e completos, condições de execução].
- Publicação e recuperação: [procedimento e autorização exigidos].

Remova campos não utilizados. Não coloque configurações pessoais, política de navegador específica de plataforma ou hipóteses de cache neste arquivo universal. Mantenha essas preferências na configuração do agente.
