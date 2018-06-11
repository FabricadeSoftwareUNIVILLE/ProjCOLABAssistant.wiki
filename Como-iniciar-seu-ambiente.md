# Como iniciar seu ambiente
1. Acesse o prompt de comando do seu sistema operacional em uma pasta raiz como c:\
2. Digite o comando: git clone https://github.com/FabricadeSoftwareUNIVILLE/ProjCOLABAssistant.git
3. Informe seu usuário e senha no github, para realizar o clone do repositório no computador local
4. Acesse o diretório digitando: cd ProjCOLABAssistant
5. Crie/acesse a sua branch de trabalho com o comando: git checkout -b nomefunc_sprintNUMERO
6. Abra o eclipse, na sua workspace de trabalho normal, acesse o menu FILE -> Import... Na próxima janela selecione na lista a opção GENERAL -> Projects from Folder or Archive e clique no botão NEXT. No campo Import source informe o caminho completo para a pasta ProjCOLABAssistant e tecle <TAB>, selecione o projeto ProjCOLABAssistant na lista de projetos. Marque as opções Search for nested project e Detect and configure project nature. Confirme no botão finish.
7. Faça as alterações no código fonte
8. Antes do final da aula, acesse o diretório ProjCOLABAssistant com o prompt de comando e digite:
git add .
git commit -m "descrição das suas alterações"
git push -u origin NOMEDASUABRANCH

**Criação do banco de dados**

create database colabassistant;

grant all privileges on colabassistant.* to 'bob'@'localhost' identified by 'bob';

flush privileges;