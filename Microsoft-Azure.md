# 

Nesta página vamos descrever todos os componentes do Microsoft Azure utilizados no SmartLearn Project. Vale ter em mente que esta é uma documentação **As-Built**, portanto não irá conter uma descrição detalhada de cada recurso, apenas como ele foi configurado.

## Azure Best Practices

### Naming Convention 

Quando estamos trabalhando com diversos recursos em Cloud, é essencial que os nomes atribuidos aos recursos os identifiquem de forma lógica, de maneira que podemos saber se o recurso é de produção, qualidade ou desenvolvimento. 

Para o SmarLearn Project, adotamos a seguinte nomemclatura:

Exemplo: **_SLP-RecursoExemplo-01_**

Sendo:

**SLP** - Para identificar os recursos do projeto SmartLearn. 

**RecursoExemplo** - Para nomear o recurso de acordo com sua finalidade.

**01** - Numero ordinal em caso de multiplos recursos com a mesma finalidade. 


### Tags 

Com a finalidade de agregar um pouco de FinOps ao projeto, utilizei as tags para facilitar a identificação dos recursos na perspectiva de custos, uma vez que podemos filtrar os recursos por tags e entender os custos aos recursos mapeados nestas tags. 

Estas tags podem ser utilizadas no Billing Dashboard para criar alertas de budget, gerenciar os custos e etc. 

**Tags utilizadas**

SmartLearn Project

Created by Dayana Aguiar


## Resource Group
É um contêiner onde você pode armazenar os recursos relacionados a uma solução no Azure.
A seguir as configurações do Resource Group _SmartLearnProject-rg_:

Segue nas screenshots abaixo um step by step das configurações utilizadas:


* Step 1: Escolha uma assinatura.
* Step 2: Escolha um nome para o grupo de recursos, levando em conta a Naming Convention.
* Step 3: Escolha a região a pretendida para a criação desse grupo de recursos.
* Step 4: Clique em avançar

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/365d6105-e5e0-4034-8585-0940eff6ab76)
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/e69b95bf-9172-489b-8e40-39dd1f5d464f)

Escolher tags que mais se identifique com o projeto e que facilite a identificação dos recursos na perspectiva de custos.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/bdc7827c-5e14-444f-9fb7-1d13b434fc20)

Passando pela validação clique em criar e aguarde o recursos ficar disponível.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/eabaec7c-f749-4ad5-ba91-8686921e7613)


## Virtual Network
É um componente lógico do Azure onde podemos definir os endereçamento de rede que iremos utilizar.
No SmartLearn Project utilizamos a faixa de endereçamento de rede 10.0.0.0/16, configurando também a Subnet 10.0.0.0/24 conforme mostrado nas imagens a seguir. 



> ### Configurando DNS



## Network Security Group (NSG)
É um componente lógico de proteção de rede, onde podemos gerenciar e proteger as conexões de entrada e saída das redes (subnets) que relacionamos a ele.

> ### Regras de entrada e saída iniciais

## Virtual Machines
Fiz a criação de três VM's para desenvolver o projeto. 
Segue abaixo uma tabela com as configurações básicas utilizadas e a seguir os screenshots da criação apenas da primeira VM.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/a145ea66-e054-418a-be21-98a77713bf66)

Step 1: Clique em criar uma máquina virtual
Step 2: Clique na opção de Máquina virtual do Azure para criarmos uma VM do zero.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/ef68d5c8-1e4f-4dea-97dc-ce33d302cb23)

Na screenshot abaixo, escolhi o grupo de recursos que criamos na etapa anterior, criei um nome para a VM de acordo com a Naming Convention, região escolhida foi East US, levando em consideração o custo. Na opção de disponibilidade e Tipo de segurança, deixei sem nenhuma redundância e padrão, respectivamente, por se tratar apenas de um projeto para estudos e treino.
No Campo "Imagem", escolhi Windows Servers 2022 para ser nosso servidor Windows.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/5afddbdf-9644-4204-885d-87638a5e37b2)

No campo "tamanho" escolhi a memória com o melhor custo benefício para o desempenho do projeto.
Demais campos foi deixada a configuração Default.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/06a499c4-7bc5-4645-b5f1-d3d185aef612)
![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/4a5c4d6a-bd8f-4a83-a812-0b29e5014ea6)

> ###  Discos

No campo "Tipo de disco de SO" escolhi SSD Standard por se tratar de um projeto para estudos e treino. Os demais campos deixei as configurações padrão.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/d1493d8a-a753-48f5-965c-bb5652cd8d08)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/f6f4033d-4b50-4735-a316-3054888e7ed4)

> ###  Rede

Nessa sessão teremos que escolher a rede, sub-rede e IP público que será alocada essa VM, caso não tenham sido criadas anteriormente, poderemos criar neste momento.

* Step 1: Nome da rede virtual de acordo com o naming convention do azure.

* Step 2: Sub-rede onde será alocada a VM

* Step 3: Nesse exemplo eu criei um novo IP público.

* Step 4: Nomear de acordo com o naming convention do azure.

* Step 5: Para esse projeto escolhi o SKU básico.

* Step 6: Atribuição estático

Em "Opções de balanceamento de carga" escolhi nenhum.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/1c06034c-0cfa-48fc-87e5-3f0bcdd12803)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/5225584a-fee3-41e4-92a2-1ab0400e6452)


> ###  Tags

Escolher tags que mais se identifique com o projeto e que facilite a identificação dos recursos na perspectiva de custos.

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/b39fb771-3fce-4c4a-b424-23b89191785b)

### Implantação da VM Realizada

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/ecdefc79-a21e-49b6-b53b-7a7700a99bb0)

![image](https://github.com/dayanaaguiar/SmartLearnProject/assets/132700797/ec072290-5722-49f0-aaeb-ee70e836a7c6)








