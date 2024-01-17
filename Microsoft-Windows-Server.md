## Iniciando o Servidor

Verificando se o Firewall do Windows encontra-se em modo Privado

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/92aa3662-4ff4-4731-85f0-123122b1c605)

## DNS

Em conexões de rede vamos iniciar a configuração do DNS local

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/c9f4c658-ca7d-4b43-9cc2-026645183615)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/ff5b0769-15ac-4f58-a2cc-de4671a14c39)

* Step 1: Clicar em Internet Protocol Version (TCP/IPV4)
* Step 2: Propriedades
* Step 3: Nesse passo estará configurado para obter o IP automaticamente, clicar na opção para digitar o IP manualmente. Digitar o IP da VM que foi setado na criação da VM no Azure.
* Step 4: Nesse passo colocar o endereço da VM que será nosso DNS, nesse caso essa VM será nosso Servidor DNS. Em Servidor DNS alternativo coloquei o endereço IP do google, pois ainda não tínhamos um servidor DSN alternativo, no momento dessa configuração.
* Step 5: Clicar em OK e posteriormente Close.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/1426bdb3-2c31-4c24-8590-d04cace9ce66)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/82c14618-0abe-4529-8b21-bfeaaa8645ee)

## Instalando Active Directory (AD)

Em Gerenciador do Servidor vamos iniciar a instalação do Active Directory
* Step 1: Painel
* Step 2: Adicionar funções e recursos

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/9647a64d-a107-4557-a9b2-b1f4def01c0f)

Nas screenshots a seguir, utilizei as configurações default, clicando apenas em next, até a tela de funções do servidor.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/bf008b19-7ddb-4780-8fd1-060fd59f0344)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/8d6c22a2-bca0-4def-990d-0d1813ded795)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/51035fb3-6838-441f-9b97-a68fe3892139)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/d883d723-9833-4455-ba3d-b66c4ac2f97d)

Nas funções abaixo escolhi Active Directory Domain Services, DHCP Server e DNS Server, serviços de arquivo e armazenamento já está selecionado por default.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/6ed6842a-90a4-4210-add9-2d63c79d496b)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/c8bf009d-3b8d-41c8-9b4f-2bf3d87b647f)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/c3cbd40e-d1bd-4947-94bc-3f10fd6cd692)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/7d7be1c5-e440-48fe-bc0b-030e86393ba7)

Em Recursos deixar os itens selecionados como padrão e clicar em Next.
Nas próximas screenshots deixar as configurações default e clicar em Next até a tela de Confirmação, onde aparece um resumo de tudo que será instalado.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/2b34f07d-8182-4b5d-b9ee-8280a7bd9cbe)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/f1a2c22e-3dc7-441b-9a3e-2fd73e88c0b5)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/1de10e11-055f-4c1a-8e3d-154b3cf4a32e)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/a2a79687-1ff9-4a15-8319-b616252e486b)

Nas screenshots abaixo clicar em Install e aguardar a mensagem após a instalação. Se tudo der certo, aparecerá a mensagem de "instalação bem-sucedida", clicar em Close e Reiniciar o Windows Server.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/13ec9b42-c21a-499c-84d6-8e129f1d0cdd)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/b21f3744-f033-4bf2-8bd7-9407fe795406)


## Promovendo o Servidor a Domain Controller

Depois da instalação do AD no Windows Server, vamos promover o nosso Servidor a Domain Controller, assim que reiniciarmos veremos um ícone de notificação no painel de controle, seguiremos os passos a seguir para iniciarmos as configurações:

* Step 1: Clicar no ícone de notificações
* Step 2: Clicar em "Promote this server to a domain controller"

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/01fc7202-3009-4295-8160-9ae827775535)

* Step 1: Adicionar uma nova floresta
* Step 2: Especificar o nome do domínio raiz 
* Step 3: Clicar em Next para avançar ao próximo passo.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/b1dde3d3-f868-4ace-8b00-b06b49da78ba)

Na screenshot abaixo utilizei as configurações default, preenchi apenas uma senha para o DSRM e cliquei em Next para avançar ao próximo passo.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/75e848ac-87cc-4788-92b0-444774021e3b)

Não vamos criar delegação DNS, portanto, clicar em Next para o próximo passo.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/152da4cf-93f5-4f79-97b2-41ca798eafa1)

Nessa tela vamos inserir um nome de domínio NetBIOS.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/7eb6b13a-f57a-4471-aa24-76f8c3bfeb6f)

Na tela abaixo deixaremos as configurações default.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/a6c6b83a-420b-428d-a88c-c1e16ee6b773)

Revisar as configurações selecionadas nessa tela e clicar em Next para verificarmos se ocorreu algum erro.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/fbac24b5-73de-4723-8132-7abb2ba1f73c)

Temos algumas informações a serem observadas, mas nada que impeça a instalação, pois apareceu a mensagem informando que os pré-requisitos foram aprovados para a instalação. Clicar em instalar e aguardar a reinicialização do sistema.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/b6c07b64-53f0-440d-b538-d05e71bed310)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/8e6e73e4-e477-4137-8fea-a0c981ab4c9c)

## DHCP

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/fbd59be2-2566-439d-8d6b-843270f544b7)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/4748ff56-1f75-4872-a1e9-4f8e77053bd3)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/afc94af0-ce62-4ae0-bfca-413777d599c2)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/45ea3c01-1ab2-405d-9be9-687338b135c1)

## Ingressando a VM - DC02 no domínio

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/95fec623-759e-4f2b-a9e4-2f3bafbee65b)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/190a0940-5fc8-4d62-9b19-a65efa37f05a)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/e4a33d12-6ef5-4395-9363-ff15ba970af7)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/6519f7ed-8c60-4382-8226-e4051db5de03)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/2e6b604a-6c88-4b44-b28e-bbbe9906978d)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/88709c9e-9c48-4d3c-a374-e5fa41a0c5c2)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/cbe8773a-c748-4527-8947-53fff7a7dadc)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/082b568b-cf97-4ca0-a1b6-d5c54eb6acd5)

## Active Directory (AD) - Configurando Usuários e Computadores

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/c0836ed4-6a32-486d-a7f8-915bb6865cbd)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/cbddf7cc-7a9f-4647-b1fd-dfb5d12413e7)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/49f381cb-aa8f-484f-ae30-3c675c856459)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/1af41b3e-59b0-4212-b246-1131918963a4)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/7a5215b3-9f9a-4139-a4e7-439fa845c0b5)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/f63409c5-7fc8-44c5-8642-94eaf41fec57)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/1756a449-5995-4653-8b77-830fee72c3e8)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/a70cf1b2-0959-415a-9844-f905f4f3a176)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/1193f57f-fd11-4d20-a307-75aca52e6c01)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/4b5ac65e-5d51-43ce-a514-68f4ab2b5caa)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/40211d04-86cb-4807-b7d1-d2d55b7796dd)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/e325601a-75ef-4165-bedb-e445688a86c5)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/9238f406-7d6a-476e-a347-761fd5fb9cef)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/056a8125-d118-409b-9e21-00647c69478a)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/43a2877f-dbeb-436a-858b-a864f4a7541b)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/4c8a1227-0eff-4414-ac90-c5b787087035)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/53a32b38-7700-4f3a-80ff-9b730f5cf2ac)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/521aa4fe-c100-460e-929b-c4eede0d1af0)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/21c13474-d445-4a31-8a15-a151ce780eb9)

## Promovendo VM DC02 em Backup da VM DC01

Com o Active Directory (AD) instalado na VM DC02, adicionei o DC02 no dominio já criado anteriormente.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/4eba2a3e-e69c-4e93-a571-f3e6a4b9bcfb)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/4ed00325-77d0-42c7-b4e7-c457402f939d)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/768e7b25-0d08-4ff3-b819-6dd486ceb862)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/b7180529-7d16-40bb-b14c-9bb6c63bf44a)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/ac6030e4-104e-421f-88d8-17767bd63dd8)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/34525b57-6bd5-4671-ad1b-86ad2ec21c25)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/935f6be8-010c-4054-ae56-85ddd94f12f4)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/0bae0522-9a57-4efa-b2f7-7f3ce1c14983)

## VM FILESHARE01 Adicionada ao Domínio

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/261b7988-962b-4365-9c31-0d11ec465e6e)

## Gerenciando Group Policy Management (GPO)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/1c68b864-e61f-4daa-a587-cb5c602a4552)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/bad7d6a4-00d4-44c2-9ea2-c069b4b96e11)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/a459896e-1ea0-4573-9d14-178def5bbfa7)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/da8d4089-9aba-4d91-8599-13a3219aa0a7)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/8a03fcd3-79b8-477b-9ea6-eac010ba3d96)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/0cc717ce-da19-4b65-8192-dbe5b3833f3c)

## Wallpaper

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/9c03a235-7c6c-4b57-bf91-7ea21b936ebc)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/c4a1245a-7e3d-458a-8ab5-7f5e8d74f095)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/0f1a7229-ffb2-41f3-bb9f-6cdc8b232b05)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/e47e73a0-9b98-4d96-a2aa-6f4fac316ed6)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/1274eaa5-b4e8-4f7b-868d-d442f3081790)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/6eff8a89-a24c-4c63-a7f2-91d9df0b0182)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/9dff89a1-a9fe-41a9-bd83-bc315226694e)

## Probindo Acesso ao Painel de Controle

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/579e0409-3780-432c-9370-084591942a3e)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/5bd155cc-9407-4b59-88cd-cb58910075fc)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/459c8b31-0996-40f7-9953-1d468720b839)

## Proibindo Acesso ao Prompt de Comando

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/5c54e422-d990-4006-9efd-295e94c8552e)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/f145010f-8f5b-4e3f-9896-29d400f2b7c7)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/9bc0806e-30d1-4088-ba82-89e185bd608b)

## Proibindo Todo o Acesso ao Armazenamento Removível

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/de995c21-7e1d-477c-9354-05c3d90ebbb7)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/8cee3214-c0e4-4e5f-bf0b-ac41d9c11194)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/c76bb7c5-bae4-4217-9518-a8092ac5469f)

## Estabelecendo um comprimento mínimo de senha

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/b74747a6-5015-4f1b-8d93-c5d6551e6f0e)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/d3ca8a69-a09b-4191-bae8-9b3399361eb7)

## Desabilitando o Acesso a Conta Convidado

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/6bc932d7-9722-4389-84bd-9d0cb409d89e)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/95d480d5-f654-49aa-a911-d310f47f3df5)

## Proibindo que usuários façam instalações

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/66e3c0f0-e797-4be2-98bf-54bdde8c3b5c)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/6ece5785-9256-4aac-af28-f6b57d66cbd5)

## Habilitando a Group Policy Organization (GPO)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/43f08cd9-c0fd-45b5-a7dd-8bccbe0a10d4)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/100a5180-01fe-4214-b83d-ce9c422229cc)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/8bc5028b-9693-4a9e-ae9a-416a1b6cdfe7)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/721db907-b964-4aaf-9da0-c452d828b57e)

## Testando algumas Políticas Aplicadas

Prompt de Comando
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/b0bb3cf0-6bb7-4d05-ab59-3aa0f5f434aa)

Instalação
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/3cc7b1f2-0dde-4aa5-965c-8d48591da3ad)

Wallpaper
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/c2b7857d-e4e3-4c9a-b173-a09260d3d978)


