O padrão de alteração em código seguirá o padrão básico do Git Flow:

<img width="801" height="400" alt="image" src="https://github.com/user-attachments/assets/fd5aecf9-aa56-4f16-8a31-5951c128d36d" />

Para cada tarefa/alteração necessária, é preciso: 

1. **Criar uma Issue** e, em seguida, associar-se a ela.
2. Entrar na branch `dev` e dar pull (manter atualizada).
3. Começar o desenvolvimento/alteração.
4. Após feitas as alterações, criar uma nova branch com o padrão: `<número-da-issue>-<titulo_da_issue_sem_preposicoes>`.
5. Executar `git add .`.
6. Executar `git commit -m 'fix <numero-da-issue> - <titulo_da_issue>'`.
7. Executar `git push origin <nome-da-branch>`.

Após isso, no git hub remoto, basta abrir um pull request **para a branch dev**.

Esse padrão auxilia a manter referências e um histórico de atividades no projeto.