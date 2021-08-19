## Arquitetura

* ### Descreva, com base no que você conseguiu descobrir sem acesso ao fonte, como funciona o serviço. Qual o servidor Web? Qual a linguagem de programação? Como é a interação? No máximo uma página.

    Primeiramente o website possui https(Hyper Text Transfer Protocol Secure) ou seja o site possui uma segurança nos dados que estão sendo tramitados, sendo eles criptografados para impedir que outros sem autorização acessem, além de que quando vemos o status de domínio, o Artstation consta como: "clientDeleteProhibited","clientTransferProhibited" e "clientUpdateProhibited" que são status de bloqueio do domínio para que ele não seja atualizado, deletado ou transferido, normalmente utilizado para prevenir possíveis pessoas más intencionadas. Indicando que o site tem uma defesa para o seu dominio(www.artstation.com)

    Descobre-se que qual servidor web o www.artstation.com está hospedado utilizando o "WHOIS" e outras aplicações como https://lookup.icann.org (governamental) é "CHIN.NS.CLOUDFLARE.COM" e "DOM.NS.CLOUDFLARE.COM" provido pela CloudFlare Inc utilizando o ip:"104.16.226.51", o domínio expira dia 14/05/2024 caso não seja renovado e o domínio foi adquirido dia 14/05/2005 utilizando um localizador de ip, descobre-se que o servidor em que o website está hospedado se localiza em são Francisco na Califórnia(EUA). 

    Quanto a linguagem utilizada, inspecionando a pagina percebe-se que as principais são CSS, JS, HTML além de utilizar de apis da google, utilizar bastante referencias para ferramentas de outros sites, como "www.google-analytics.com","https://fontawesome.com","www.googletagmanager.com" sendo alguns desses para receber feedbacks mais precisos de analises dos clientes do site. do ponto de vista de programação o site é muito bem enxuto e organizado, o arquivo "Index" bem proposto e curto. 
    
    

104.16.226.51  
https://www.localizaip.com.br  
https://lookup.icann.org/lookup  
https://www.meuenderecoip.com/descobrir-ip-do-site.php  