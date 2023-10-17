=== Pré Requisitos ===
Para cada projeto que o Turbonomic vai “trazer”, as seguintes APIs devem estar ligadas:
-Compute Engine API
-Cloud Billing API
-Cloud Resource Manager API
-BigQuery Data Transfer API

As APIs de cada Project são ativadas em **APIs and Services -> Library**

=== Início do Procedimento ===
Procedimento Criação do Project. Para isolarmos e organizarmos, é preferível criar um project exclusivo para o IBM Turbonomic.

1- Crie um novo Project em sua Organization e dê um nome qualquer (Exemplo: TurbonomicProject)

2- Ative as seguintes APIs deste novo Project, indo em APIs and Services -> Library. Efetue a busca na caixa, clique nele e depois Enable
APIs necessárias:
**Compute Engine API, Cloud Billing API, Cloud Resource Manager API, BigQuery Data Transfer API**

3- Dentro deste Project, vá em **IAM & Admin -> Service Accounts -> Create Service Account**

4- Dê um nome a esta conta (exemplo: svc-turbonomic) e uma descrição (exemplo: Turbonomic Conta de Servico). Copie e tenha em mãos o e-mail criado desta conta (será nome_da_conta@project_id.iam.gserviceaccount.com) e clique em **Done**.

5- Clique na conta recém criada e depois na aba Keys -> Add Key -> Create new Key -> JSON -> Create. Salve o arquivo em um local seguro pois iremos usar mais tarde.

# Procedimento Criação das Roles:
6- Altere o nível da console (scope) para o nível da Organization e abra o Cloud Shell Terminal
Faça o upload dos dois arquivos anexados para seu Cloud Shell utilizando a função de upload nos 3 pontos (canto direito superior)
TurbonomicSaAccessOrg.yaml
TurbonomicSaAccessProject.yaml
TurbonomicSaProjectAction.yaml

7- Execute o comando abaixo, que criará a role de acesso a Org, substituindo o ORG_ID para seu ID de organização.

`gcloud iam roles create IBMTurbonomicMinAccessOrgRole --organization=ORG_ID --file=TurbonomicSaAccessOrg.yaml`
`gcloud iam roles create IBMTurbonomicMinAccessRole --organization=ORG_ID --file=TurbonomicSaAccessProject.yaml`
`gcloud iam roles create IBMTurbonomicMaxAccessRole --organization=ORG_ID --file=TurbonomicSaProjectAction.yaml`

Isto criará três Roles necessárias para a PoV, que precisamos agora anexá-las a conta.

8- Altere o escopo para o da Organization (raíz). IAM & Admin -> IAM -> Add Service Principal. Em new Principals, coloque o e-mail da conta criada no passo 3 (será [nome_da_conta@project_id.iam.gserviceaccount.com](mailto:nome_da_conta@project_id.iam.gserviceaccount.com)). As roles serão as duas custom (Turbonomic Role: Min Access - Project + Turbonomic Role: Access - Organization) e uma padrão da GCP (Billing Account Viewer). Atenção: serão 3 roles no total (4 se desejar adicionar a role que permite executar ações). Clique em Save.

9- De posse do JSON, o resto faremos ao vivo em uma sessão remota.