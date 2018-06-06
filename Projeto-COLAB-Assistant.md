# Como iniciar seu ambiente
1. Acesse o prompt de comando do seu sistema operacional em uma pasta raiz como c:\
2. Digite o comando: git clone https://github.com/FabricadeSoftwareUNIVILLE/ProjCOLABAssistant.git
3. Informe seu usuário e senha no github, para realizar o clone do repositório no computador local
4. Acesse o diretório digitando: cd ProjCOLABAssistant
5. Crie/acesse a sua branch de trabalho com o comando: git checkout -b nomefunc_sprintNUMERO
6. Abra o eclipse, na sua workspace de trabalho normal, acesse o menu FILE -> Import... Na próxima janela selecione na lista a opção GENERAL -> Existing Projects into Workspace e clique no botão NEXT. No campo Select root Directory informe o caminho completo para a pasta ProjCOLABAssistant e tecle <TAB>, selecione o projeto ProjCOLABAssistant na lista de projetos. IMPORTANTE: VERIFIQUE SE A OPÇÃO COPY PROJECTS INTO WORKSPACE ESTA NÃO MARCADA. Confirme no botão Finish.
7. Faça as alterações no código fonte
8. Antes do final da aula, acesse o diretório ProjCOLABAssistant com o prompt de comando e digite:
git add .
git commit -m "descrição das suas alterações"
git push -u origin NOMEDASUABRANCH