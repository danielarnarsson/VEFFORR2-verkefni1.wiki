1. Hvað er Ubuntu Server? Útskýrðu með eigin orðum (50 orð). (0.5%)

   Ubuntu server er tegund af Ubuntu sem er sérhannað fyrir netþjóna.  
   Ólíkt Ubuntu Desktop hefur það lítið af svokölluðum desktop pökkum og  
   hefur netþjóna pakka í staðin. Það inniheldur ekkert GUI by default  
   heldur bara CLI.  
  

2. Apache eða Nginx vefþjónn (http server)? Hvað gera þeir? Hver er munurinn á þeim?
(lágmark 50 orð). (0.5%)

   Apache er mjög öflugt, hefur almennt séð meiri stuðning og stærra community. Nginx er light-weight og er auðveldara í 
   uppsetningu. Apache og Nginx eru svokölluð "HTTP web server software". Það er hugbúnaður sem fer á servera/tölvur til 
   að búa til "Web server" (vefþjónn á íslensku). "Web server" processar http requests fyrir síðurnar sem hann geymir 
   og sér svo um að senda rétta síðu til browsersins sem senti requestið. Server sem er bara með HTTP 
   web server software kallast "Static web server" og getur bara þjónað static content. Þú þarft að bæta við meiri 
   hugbúnað, yfirleitt application server og database, til að þjóna dynamic content. Ég mun nota Nginx því það er meiri 
   stuðningur á því á netinu fyrir Flask.  


3. Eftirfarandi application servers (ásamt fleirum) er hægt að nota fyrir python á server. Berðu
þá saman (kosti og galla) og útskýrðu nánar tilgang þeirra. (lágmark 100 orð). (1%)


   1. Common Gateway Interface (CGI)  
      CGI er interface sem segir vefþjóninum hvernig á að senda til og ná í gögn frá application.  
      Kostir:
        

   2. mod_python  
        

   3. FastCgi and SCGI  
      text  

   4. mod_wsgi  
      text  

   5. Gunicorn  
      text  

   6. uWSGI  
      text  

4. Útskýrðu ferlið og tengsl milli Ubuntu, vefþjóni og application server útfrá request/respone
frá biðlara (client) (lágmark 50 orð og skýringamynd) (0.5%)

5. Hvað er pip og tilgangur þess? (0.5%)

6. Hver er helsti munurinn á http 1.1 og http 2.0 (0.5%)

7. Hvað er SSH og SSH key. Hvenær er heppilegt að nota SSH key? (0.5%)

8. Hvað er ,,two-factor authentication" Komdu með dæmi og kosti og galla. (0.5%)

9. Hvað er IPv6, skiptir það einhverju máli? kostir og gallar. (0.5%)

10. Settu upp flask á Ubuntu 16.04 á Digital Ocean. Skrifaðu nafnið þitt með python, html og css
í rauðum lit. (5%)