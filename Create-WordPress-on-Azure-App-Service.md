## Neste tutorial farei o deploy do WordPress utilizando o Marketplace do Azure (Pass)


Nesta página inicial clico em Create a resource, na barra de pesquisa digito Wordpress, seleciono WordPress on App Service, depois clico em Create.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/63910e66-ba8a-4d5f-894e-3f514dce41b9)


Nas configurações abaixo, selecionar um grupo de recursos ou selecionar um novo se for o caso.
Em Hosting details escolha a região e dê um nome para o seu web site. Optei pela região East Us 2 por ter o melhor custo e latência.
Em Hosting Plans optei pelo plano Standard pelo custo benefício. Selecione o idioma do seu website e uma conta admin para acesso.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/c1f290aa-7e68-41df-8ce8-4599e8482256)


Em Addons, deixei as informações de e-mail do Azure e CDN, selecionados por padrão. Deixei Storage Account e Virtual Network como New.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/c01db033-b8fb-47fd-8857-a489acfc6ce0)


Em Deployment temos a opção de adicionar um ambiente teste, para fazermos alterações com segurança antes de implantá-las. Optei por deixar desabilitado a opção de Add staging slot, por se tratar de um deploy para aprendizado.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/862c089f-12ba-4d6c-b7a8-0b5ccefac53c)


Em tags coloquei as tags utilizadas nesse projeto para melhor organização de custos.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/d6747777-f593-4362-968e-bd494f4729aa)


Em Review + create sempre faço uma revisão nas configurações selecionadas, estando tudo certo clico em Create.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/d4788bdb-7d85-45ea-8a8d-15b74b27eda5)



Com o deploy concluído, clico em ir para o recurso para abrir a página web criada.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/412208ae-c0fc-4d05-abf9-08c19ce0b4fb)


Em Default domain clicar no link da página.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/a46bc413-af45-40e0-b3e4-47640a35723a)


Quando clicarmos no link vai aparecer uma mensagem de que o WordPress está sendo instalado.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/ea3cb20d-8a50-4e77-a114-4bed94fe4ece)


Assim que a página padrão aparecer, na frente do domínio colocaremos "/wp-admin" para acessarmos as configurações da página.
https://slpwebapp.azurewebsites.net/wp-admin


Quando abrir a tela abaixo podemos personalizar o site, clicando em Aparência e depois em Adicionar novo tema.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/5ec277be-b2c0-4341-9dee-92c3a6bf3d9b)


Fazer a instalação de um tema a escolha e clicar em Ativar. Vai abrir a página com o nome tema, para personalização.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/8b0e6e40-75fa-416a-9c6a-8b9592b0436c)


Feita todas as personalizações e configurações no site, o mesmo ficou dessa forma.
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/ad841cf9-2777-4cbc-bb14-f9070850cf2f)


