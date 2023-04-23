### Requisitos

- Seu site Moodle deve usar HTTPS.

- Você deve usar uma conta organizacional do Google Workspace. É possível usar uma conta pessoal, mas você terá que passar pela verificação do Google antes de usar em produção.

- Os professores que utilizarão o plugin Google Meet™ para Moodle também deverão possuir uma conta na mesma organização. Se você usar uma conta pessoal, isso não é necessário.

### Criar um projeto do Google

Para configurar um cliente OAuth 2 do Google, faça login no [Google Developers Console](https://console.developers.google.com/project) e clique na seta ao lado de "Selecionar um projeto".

![selectaproject](https://ronefel.nimbusweb.me/box/attachment/8668581/pyqeu38fle5wb762xymo/EWMDoZr7kt5EYovI/selectaproject.png)

Clique em 'Criar um novo projeto'

![newproject](https://ronefel.nimbusweb.me/box/attachment/8668585/8coy6q7zeawrtiheo1ip/4Z1VLbv0nYNYeQ7T/newproject.png)

Insira um nome. O nome não é visível para ninguém, então você pode escolher qualquer nome que desejar.

![projectname](https://ronefel.nimbusweb.me/box/attachment/8668587/mww1uumsw1kdckgyktb7/SRb0eYgkWIU7HhqQ/projectname.png)

### Ativar APIs do Google

Para que o plugin Google Meet™ para Moodle funcione, você precisa habilitar a API do Google Agenda e a API do Google Drive.

[Abra a biblioteca de API](https://console.developers.google.com/apis/library) no console de API do Google. A Biblioteca de APIs lista todas as APIs disponíveis, agrupadas por família de produtos e popularidade.

Pesquise por **Google Calendar API** e clique no botão Ativar.

![enablecalendarapi](https://nimbusweb.me/box/attachment/4862998/m3floatnm6dm0d7ckx94/BWqkcGJaRiILrsev/enablecalendarapi.png)

Pesquise por **Google Drive API** e clique no botão Ativar.

![enabledriveapi](https://nimbusweb.me/box/attachment/4863004/fgzh36wg2n0oastq4kal/AzqXiRIXHIIPab9F/enabledriveapi.png)

Se solicitado, aceite os Termos de Serviço da API.

### Obter ID e chave secreta

Abra a página de [Credenciais](https://console.developers.google.com/apis/credentials) no console "APIs e serviços".

Clique em **Criar credenciais > ID do cliente OAuth**.

![createclientid](https://nimbusweb.me/box/attachment/4863109/viqz7ylh47wnnpizvfwe/mI1aue38yTOccgzU/createclientid.png)

Para criar um ID do cliente OAuth, você precisa primeiro definir o nome do produto na tela de consentimento, clique no botão **Configurar tela de consentimento**.

Se você estiver criando com uma conta organizacional do Google Workspace, selecione **Interno** na seção User Type. Lembrando que os professores que utilizarão o plugin Google Meet™ para Moodle também deverão possuir uma conta na mesma organização.

> Se você não tiver uma conta organizacional, precisará selecionar **Externo** e passar pelo processo de verificação do Google. Para saber mais, visite [Unverified Apps](https://support.google.com/cloud/answer/7454865?hl=en&ref_topic=3473162) e [Verify your site ownership](https://support.google.com/webmasters/answer/9008080?visit_id=638178567851573730-2030925702&rd=1).

Na etapa 1, **Tela de consentimento OAuth**, insira os dados do seu site Moodle. É aqui que você fornece as informações públicas que são mostradas aos usuários quando eles são solicitados a autorizar seu aplicativo. Definir um nome de produto é a informação mínima necessária, mas quanto mais informações você fornecer aqui - mais confiança os usuários terão ao conceder essa autorização.

![appinformation](https://ronefel.nimbusweb.me/box/attachment/8668599/u3vo0uv83v6clwol5to5/Dhne4GZQJuftg3ak/appinformation.png)

Na etapa 2, **Escopos**, clique no botão **Adicionar ou remover escopos** e adicione os escopos abaixo:
* https://www.googleapis.com/auth/calendar.events
* https://www.googleapis.com/auth/drive

![addscopes](https://nimbusweb.me/box/attachment/4863249/gs57ei43wa3p09lz4rrm/1vFZWE9rGZbb1rhD/addscopes.png)

Clique no botão **Salvar e continuar**.

Retorne para [Credenciais](https://console.developers.google.com/apis/credentials) no console "APIs e serviços".
Clique em **Criar credenciais > ID do cliente OAuth** novamente.

Em Tipo de aplicativo, selecione **Aplicativo da Web**.

![selectwebapplication](https://nimbusweb.me/box/attachment/4863100/a6hzyv9oel8q7g3baaqo/ErUefqlpGZHHwsZn/selectwebapplication.png)

Clique para adicionar um URI de redirecionamento autorizado. Isso deve ser definido como "url do seu site moodle + /admin/oauth2callback.php". Se o seu site Moodle está acessível em https://lemon.edu/ então a URL de retorno de chamada deve ser definida como https://lemon.edu/admin/oauth2callback.php.

![createoauthclientid](https://ronefel.nimbusweb.me/box/attachment/8668637/83ykv56wh10vt3126c7t/GSkVuuiHJA5lpN6H/createoauthclientid.png)

Após salvar as informações nesta página, o Google fornecerá o ID do cliente e o Segredo do cliente que você precisa inserir no Moodle.

![oauthclientcreated](https://ronefel.nimbusweb.me/box/attachment/8668648/we630qdfw6dnyzmoi7ml/TQpfOXWCO4SyJGbg/oauthclientcreated.png)

### Criar o Serviço OAuth do Google

Vá para Administração do site > Server > Serviços OAuth 2 e clique para adicionar um serviço Google.

![oauth2services](https://ronefel.nimbusweb.me/box/attachment/8668743/2evrwx1s1tfetaoauvox/dQB1WV4LV3dWgo2w/oauth2services.png)

Informe o Nome, o ID do cliente, o Segredo do cliente e na opção 'This service will be used' selecione 'Internal services only'. Não altere os outros campos.

![createnewservicegoogle](https://ronefel.nimbusweb.me/box/attachment/8668750/obqhxywdo59ykoo3f9uv/tZa1f0cFohF8f7eN/createnewservicegoogle.png)
