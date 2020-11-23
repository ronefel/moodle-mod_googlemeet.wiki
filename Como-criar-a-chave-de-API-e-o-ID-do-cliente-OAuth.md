### Requisitos

- Seu site Moodle deve usar HTTPS.

- Você deve usar uma conta organizacional do Google Workspace (antigo G Suite) para criar as chaves. É possível criar as chaves com uma conta pessoal, mas você terá que passar pela verificação do Google antes de usa-los em produção.

- Os professores que utilizarão o plugin Google Meet™ para Moodle também deverão possuir uma conta na mesma organização. Se você pretende criar as chaves com uma conta pessoal, isso não é necessário.

### Criar um projeto do Google

Acesse o [Console de API do Google](https://console.developers.google.com/project). Clique em **Criar projeto**, insira um nome e clique em **Criar**.
![createproject](https://nimbusweb.me/box/attachment/4862985/crqyqsydxizgy2z6n8ln/42DZLY3WHTgpEzrl/createproject.png)

### Ativar APIs do Google

Para que o plugin Google Meet™ para Moodle funcione, você precisa habilitar a API do Google Agenda e a API do Google Drive.

Para ativar as APIs, faça o seguinte:
1. [Abra a biblioteca de API](https://console.developers.google.com/apis/library) no console de API do Google. A Biblioteca de APIs lista todas as APIs disponíveis, agrupadas por família de produtos e popularidade.
2. Pesquise por **API do Google Agenda** e clique no botão Ativar.
![enablecalendarapi](https://nimbusweb.me/box/attachment/4862998/m3floatnm6dm0d7ckx94/BWqkcGJaRiILrsev/enablecalendarapi.png)
3. Pesquise por **Google Drive API** e clique no botão Ativar.
![enabledriveapi](https://nimbusweb.me/box/attachment/4863004/fgzh36wg2n0oastq4kal/AzqXiRIXHIIPab9F/enabledriveapi.png)
4. Se solicitado, aceite os Termos de Serviço da API.

### Obter chaves de acesso

Para adquirir a chave API, faça o seguinte:

1.  Abra a página de [Credenciais](https://console.developers.google.com/apis/credentials) no console "APIs e serviços".
1.  Clique em **Criar credenciais > Chave de API**.
![createapikey](https://nimbusweb.me/box/attachment/4863017/cn73dp9stlph2gfci0oy/gptPL6uVTz7Xscwl/createapikey.png)
1.  Edite a chave de API recém-criada.
1.  Selecione Referenciadores de HTTP (sites da Web) na seção Restrições do aplicativo.
1.  Insira pelo menos uma restrição na seção Restrições de sites. Para saber mais, visite [Adding HTTP restrictions](https://cloud.google.com/docs/authentication/api-keys?hl=en&visit_id=637409763149561891-468274355&rd=1#adding_http_restrictions)
![restrictapikey](https://nimbusweb.me/box/attachment/4863118/hc9uy2vivgr2omszcb3h/399KsrQEFwlYE4Vk/restrictapikey.png)
1.  Clique no botão **Salvar**.


Para adquirir o ID do cliente OAuth, faça o seguinte:

1.  Abra a página de [Credenciais](https://console.developers.google.com/apis/credentials) no console "APIs e serviços".
1.  Clique em **Criar credenciais > ID do cliente OAuth**.
![createclientid](https://nimbusweb.me/box/attachment/4863109/viqz7ylh47wnnpizvfwe/mI1aue38yTOccgzU/createclientid.png)
1.  Para criar um ID do cliente OAuth, você precisa primeiro definir o nome do produto na tela de consentimento, clique no botão **Configurar tela de consentimento**.
1.  Se você estiver criando com uma conta organizacional do Google Workspace, selecione **Interno** na seção User Type. Lembrando que os professores que utilizarão o plugin Google Meet™ para Moodle também deverão possuir uma conta na mesma organização.
    > Se você não tiver uma conta organizacional, precisará selecionar **Externo** e passar pelo processo de verificação do Google. Para saber mais, visite [Unverified Apps](https://support.google.com/cloud/answer/7454865?hl=en&ref_topic=3473162).
1.  Na etapa 1, **Tela de consentimento OAuth**, insira os dados do seu site Moodle.
1.  Na etapa 2, **Escopos**, clique no botão **Adicionar ou remover escopos** e adicione os escopos abaixo:
    * https://www.googleapis.com/auth/calendar.events
    * https://www.googleapis.com/auth/drive
![addscopes](https://nimbusweb.me/box/attachment/4863249/gs57ei43wa3p09lz4rrm/1vFZWE9rGZbb1rhD/addscopes.png)
1.  Clique no botão **Salvar e continuar**.
1.  Retorne para [Credenciais](https://console.developers.google.com/apis/credentials) no console "APIs e serviços".
1.  Clique em **Criar credenciais > ID do cliente OAuth** novamente.
1.  Em Tipo de aplicativo, selecione **Aplicativo da Web**.
![selectwebapplication](https://nimbusweb.me/box/attachment/4863100/a6hzyv9oel8q7g3baaqo/ErUefqlpGZHHwsZn/selectwebapplication.png)
1.  Insira a URL do seu site Moodle na seção Origens JavaScript autorizadas.
![authorizedorigins](https://nimbusweb.me/box/attachment/4863136/eu6z1ubxdazblv8mqw1m/3S1dCTeKXq9mF29J/authorizedorigins.png)
1.  Clique no botão **Salvar**.

Retorne para a página [Credenciais](https://console.developers.google.com/apis/credentials) para ver as chaves.

> ©2018 Google LLC All rights reserved.<br/>
> Google Meet and the Google Meet logo are registered trademarks of Google LLC.