**Obs: Hoje já possuimos uma estrutura para acessar a api, então apenas precisamos fazer com que essa ação seja feita diretamente para uma loja usando o seu id**

#### 1º Passo: Achar o arquivo na qual faz esse "checker" dentro do metodo "def perform" comentar a linha de codigo que faz isso e depois colocar de comentar colocar esse codigo.
* company_auths = CompaniesSourcesAuth.where(id: "numero do id da loja")

#### 2º Passo: Colocar o buybug e no console do ruby chamar esse codigo.
* CheckWebmotorsLeads.new.perform

#### 3º Passo: Achar o lead que está procurando com alguns codigos que estão no wiki de  dicas do console


OBS: wb_leads.select{ |item| item.anuncio.blindado.present? }