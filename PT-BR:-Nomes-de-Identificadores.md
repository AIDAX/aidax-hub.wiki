[![AIDAX logo](https://raw.githubusercontent.com/AIDAX/aidax-hub/master/files/img/logo/logo2-less.png)](http://aidaxbi.com/)  
#AIDAX - Identificadores

CEO - @gustavopalencia
CTO - @thelinuxlich  
GP - @gustavomiranda  
Dev - @astfarias  
*version*: 0.1  

----------
Neste documento você encontrará listas de sugestões para nomes de identificadores de capturas e propriedades AIDAX que podem ser usados em seu produto digital para os mais diversos tipos de capturas (para entender os tipos de captura, veja o Documento de Integração).    

Esta lista é composta de sugestões de nomes que são contextualizados por nosso serviço, então use sempre que possível.    

Caso não encontre um nome, fique a vontade para personalizar seus próprios identificadores de captura e nos sugerir novos.  

###Glossário  
#####**Captura**  
Qualquer ação que realiza uma requisição à API AIDAX, como identificação, eventos, objetivos, transações, alteração de atributos etc..  
#####**Identificador**  
Rótulo de identificação de uma captura, como **sing_in** para identificar que a captura se trata de um login.  
#####**Nome**  
Atributo do identificador que segue requisitos de sintaxes definidos neste documento.   
#####**Propriedade**  
Informações sobre a captura, como *url* de uma captura, do tipo evento, de *pageview*.  
#####**Atributos**  
Dados do perfil do visitante.  

----------

##Identificadores de Capturas  
São os nomes da captura, como:
```javascript
//Evento de pageview, onde 'pageview' é o nome do identificador
ax.event("pageview", {"name":"Home"});

//Evento de adição de Item de Interesse a uma lista de favoritos
ax.event("item", {"name":"maçã","item_list":"frutas", "item_user":"Frutas que Gosto"});

//Objetivo de Visitante de Cadastro de Usuário
ax.goal("sing_up", true, false {"email":"email@aidax.com.br"});

//Objetivo de Sessão de login de Usuário
ax.goal("sing_in", true, true {"email":"email@aidax.com.br"});
```
####Lista de Nomes para Identificadores de Capturas
 > 
- **pageview**: Visualizações de páginas;   
 - *name*: id da page se necessário;  
 - *url*: windows.location.href da page;  
 - *section*: Seção específica acessada no produto;  
 - *time_spent*: Tempo de visualização usando [TimeMe.js][t1] ou similar;  
- **sing_up**: Cadastro de usuário;  
 - *email*: id da tentativa de sing_up;  
 - *activation*: Caso o cadastro tenha sido ativado por email ou outro método;  
 - Outros dados são enviados por ax.identify;  
Não enviar senhas;  
- **sing_in/login**: Acesso ao produto;  
 - *email*: id da tentativa de sing_in;    
- **subscribe**: Inscrição em lista;  
 - *name*: Nome da lista;  
 - *email*: id da inscrição;  
 - *friendly_name*: Nome do visitante inscrito;  
 - *activation*: Caso o cadastro tenha sido ativado por email ou outro método;  
 - Confirmar se já existe um visitante com este email;  
 -- Existe: caso não tenha algum dos dados passados nesta captura, deve adicionar ao perfil usando ax.identify;  
 -- Não existe: adicionar os dados capturados ao perfil usando ax.identify;  
- **registration**: Outros cadastros;  
 - *name*: Nome do cadastro;  
 - *email*: Usado no cadastro;    
- **item**: Adição de item de interesse a uma lista qualquer, como carrinho de compras;  
  - *name*: Nome do item;  
  - *list_item*: Lista a qual o item pertence;  
  - *list_user*: Lista do usuário a qual o item foi adicionado;  
  - *amount*: Quantidade de itens adicionados;  
- **search**: Busca;  
 - *word*: Palavras buscadas;   
- **click**: Clique em item específico;   
 - *name*: Nome do item da ação;   
 - *type*: Tipos de click como link/button/video/news/menu/information/outros;  
 - *section*: Seção proveniente da ação;  
- **banner_click**: Clique em um banner;   
 - *name*: do banner;  
Ver a seção sobre captura de banners neste documento;  
- **download**: Download de conteúdo;  
 - *name*: Nome do download;   
 - *section*: Seção do download;
- **upload**: Envio de conteúdo;  
 - *name*: Nome do upload;   
 - *section*: Seção do upload;
- **help/contact**: Pedido de ajuda ou atendimento;  
 - *issue*: id da requisição;  
 - *subject*: Assunto da requisição;  
 - *email*: email do Visitante;  
 - *friendly_name*: Nome do visitante;  
 - *phone*: Telefone de contato;  
 - *cellphone*: Celular de contato;    
 - *title*: Título da requisição;    
 - *description* - Texto da requisição;    
 Estas propriedades correspondem a requisição de help/contact, não são dados do perfil do Visitante. Para atribuir dados ao perfil veja a seção de Atributos de visitante neste documento;  


####Limites de Identificadores de Captura
>   
- Quantidade de caracteres: 40;     
- trim e lowercase por padrão;     

[t1]: http://jasonzissman.com/timeme/index.html

----------

###Banner
Identificadores de banner devem ser configurado de acordo com o projeto.  
O formato de captura pode ser visualizado [AQUI][a3] ou em:    
http://doc.aidax.com.br/#track-banner-impressions/interactions

[a3]: http://doc.aidax.com.br/#track-banner-impressions/interactions

----------

##Identificadores de Propriedade
São nomes de propriedades que contem informações sobre a captura.     

#####Lista de Nomes de Identificadores para Propriedades 
| Identificador |||| Tipo |  
|:-|   
| email |||| String with a valid email|  
| name |||| String |  
| url |||| String with a valid URL |   
| time_spent |||| Number |  
| section |||| String |  
| issue |||| String |  
| subject |||| String |  
| phone |||| String in the format (99)9999-9999 or (99)99999-9999 |  
| cellphone |||| String in the format (99)9999-9999 or (99)99999-9999 |  
| title |||| String |  
| item_list |||| String |  
| description |||| String |  
| list_item |||| String |  
| list_user |||| String |  
| amount |||| Number |  
| activation |||| Boolean |  
| $tags |||| Array |  


####Limites de Identificadores de Propriedades
> 
- Quantidade de caracteres: 30;     
- Quantidade de Propriedades por captura: 20;  
- Quantidade de caracteres por Propriedade: 254;   
- trim, lowercase e truncated por padrão;    
- Não aceita: Array (além de $tag) ou Objetos;  
- AIDAX rejeita identificadores com pontos, string vazia, undefined ou null;  


----------
###Identificadores de Atributos para Usuários

Estes atributos são adicionados ao perfil de usuário do visitante e quando enviados com estes identificadores serão contextualizados pelo AIDAX para gerar métricas automáticas, como no exemplo abaixo:  

```javascript
//Identificação de Visitante
ax.identify("email@aidax.com.br", {
  "first_name":"José",  
  "last_name":"Silva",
  "country":"Brasil",
  "state":"SP",
  "city":"Mogi das Cruzes",
  "phone":"(11)2378-8232",
  "website":"http://aidaxbi.com",
  "facebook":"https://www.facebook.com/aidax.metrics",
  "age":25,
  "gender":"M",
  "avatar":"https://www.gravatar.com/avatar/205e460b479e2e5b48aec07710c08d50"
});
```

####Lista de Nomes para Identificadores de Atributos
> 
**country** - string  
**state	** - string  
**city** - 	string  
**street** - 	string  
**neighborhood** - 	string  
**postal_code** - 	string  
**age** - 	integer  
**avatar** - 	String with a valid URL  
**birthday** - 	String in the format DD/MM/YYYY  
**first_name** - 	String  
**last_name** - 	String  
**friendly_name** - 	String  
**gender** - 	String containing M or F  
**phone** - 	String in the format (99)9999-9999 or (99)99999-9999  
**cellphone	** - String in the format (99)9999-9999 or (99)99999-9999  
**social_id** - 	String containing the visitor national ID(Ex.: RG, CPF, SSN, etc.)  
**title** - 	String  
**description** - 	String  
**work	** - String  
**website** - 	String with a valid URL  
**facebook** - 	String with a valid URL  
**twitter** - 	String with a valid URL   
**linkedin** - 	String with a valid URL   
**googleplus** - 	String with a valid URL   

Qualquer outro campo personalizado pode ser enviado seguindo as seguintes regras:  
> - Nome do identificador em inglês.  
> - Usar "_" para separar identificadores compostos.  
> - Classe gramatical: Substantivo (ex: pageview, registration);  

####SOCIAL
Estes atributos são capturados automaticamente usando e-mail de identificação do Visitante.  
> 
**twitter_photo**  
**facebook_photo**  
**linkedin_photo**  
**gravatar_photo**  
**pinterest_photo**  
**behance_photo**  
**instagram_photo**  
**soundcloud_photo**  
**steam_photo**  
**skype_photo**  
**name**  
**last_name**  
**full_name**  
**website**  
**organization**  
**organization_title**  
**country**  
**continent**   
**age**  
**gender**  
**location**  
**youtube**  
**linkedin**  
**facebook**  
**twitter**  
**github**  
**googleplus**  
**flickr**  
**instagram**  
**behance**  
**soundcloud**  
**steam**  
**skype**  


##Identificadores Personalizados 
Identificadores personalizados podem ser adicionados a qualquer momento de acordo com a necessidade do projeto.   
Caso conheça um identificador de propriedade, captura ou atributo que seja comum e não está nestas listas, nos informe por gentileza.   

[a2]: http://doc.aidax.com.br/#include-the-user-identity-on-the-tracking-and-additional-info

###Como Criar Nomes  Personalizados
Nomes de capturas, propriedades e atributos podem ser criados a qualquer momento pelo cliente AIDAX para atender a demanda de personalização de cada produto.    
Para isso, sugerimos o seguinte padrão de sintaxe:   

**Idioma**: Inglês;  
**Nomes compostos**: Separar com “_”;  
**Classe gramatical**: Substantivo (ex: pageview, registration);   


###O que enviar para a AIDAX
Todas as propriedades ações, propriedades de ações e dados de identificação para o perfil do visitante devem ser enviados. Assim será possível criar a jornada completa de cada sessão de cada visitante e criar uma base histórica para análises temporais e de Big Data.  

###O que não enviar para a AIDAX
Dados sigilosos como senhas digitadas pelo usuário não devem ser enviados.  

----------


##Capturas

Usar diferentes tipos de capturas reduz a chance do usuário AIDAX registrar o mesmo evento múltiplas vezes, caso esse não seja o objetivo.  Assim é possível capturar o que deseja de acordo com a necessidade e contexto.     

AIDAX provê quatro (4) tipos de captura:  

- Identificação *(Identify)*  
- Evento *(Event)*  
- Objetivo *(Goal)*  
- Transação *(Transaction)*  

> Para entender cada tipo de captura, quando usar e conferir exemplos, clique [AQUI][a1] ou acesse: https://github.com/AIDAX/aidax-hub-hub/wiki/Tutorials  

[a1]: https://github.com/AIDAX/aidax-hub-hub/wiki/Tutorials

----------

##Referências

[AIDAX - Documentação Completa ](d1)  

[d1]: http://doc.aidax.com.br/)

----------

##Contatos
Em caso de dúvidas ou para tomar um café conosco, entre em contato por uma das maneiras abaixo.

Para falar especificamente sobre Integração e Instalação, envie email para:  

> - **Desenvolvedor de Integração**  
> [![email](https://raw.githubusercontent.com/AIDAX/aidax-hub/master/files/img/wiki-icons-by-flaticons.cm/email.png)](mailto:alexfarias@aidax.com.br)  [Alex Farias [AIDAX Integration Developer] - alexfarias@aidax.com.br](mailto:alexfarias@aidax.com.br)  

> - **CTO**  
> [![email](https://raw.githubusercontent.com/AIDAX/aidax-hub/master/files/img/wiki-icons-by-flaticons.cm/email.png)](mailto:alissonagiani@aidax.com.br)  [Alisson Agiani [AIDAX CTO] - 	alissonagiani@aidax.com.br](mailto:alissonagiani@aidax.com.br)

> - **Gerente de Projeto**  
> [![email](https://raw.githubusercontent.com/AIDAX/aidax-hub/master/files/img/wiki-icons-by-flaticons.cm/email.png)](mailto:gustavomiranda@aidax.com.br)  [Gustavo Miranda [AIDAX Project Manager] - 	gustavomiranda@aidax.com.br](mailto:gustavomiranda@aidax.com.br)

> - **Equipe AIDAX**    
>  [![email](https://raw.githubusercontent.com/AIDAX/aidax-hub/master/files/img/wiki-icons-by-flaticons.cm/email.png)](mailto:contact@aidax.com.br) [AIDAX - contact@aidax.com.br ](mailto:contact@aidax.com.br)    

Para outros assuntos e dúvidas, acesse:    

>| [![WebSite](https://raw.githubusercontent.com/AIDAX/aidax-hub/master/files/img/wiki-icons-by-flaticons.cm/www.png)](http://aidaxbi.com/) | [![Facebook](https://raw.githubusercontent.com/AIDAX/aidax-hub/master/files/img/wiki-icons-by-flaticons.cm/facebook.png)](https://www.facebook.com/aidax.metrics/)| [![Github](https://raw.githubusercontent.com/AIDAX/aidax-hub/master/files/img/wiki-icons-by-flaticons.cm/github.png)](https://github.com/AIDAX)| [![Phone](https://raw.githubusercontent.com/AIDAX/aidax-hub/master/files/img/wiki-icons-by-flaticons.cm/phone.png)](<tel:+551123788232>)|
| :-: | :-: | :-: | :-: | 
| [aidaxbi.com/](http://aidaxbi.com/) |  [@aidax.metrics](https://www.facebook.com/aidax.metrics/)|  [github.com/AIDAX](https://github.com/AIDAX)|  [+55(11)23788232](+551123788232)|
