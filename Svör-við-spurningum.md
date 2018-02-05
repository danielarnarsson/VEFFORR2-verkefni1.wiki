1. Hvað er Ubuntu Server? Útskýrðu með eigin orðum (50 orð). (0.5%)

   Ubuntu server er tegund af Ubuntu sem er sérhannað fyrir netþjóna.  
   Ólíkt Ubuntu Desktop hefur það lítið af svokölluðum desktop pökkum og  
   hefur netþjóna pakka í staðin. Það inniheldur ekkert GUI by default,  
   heldur bara CLI.  
  

2. Apache eða Nginx vefþjónn (http server)? Hvað gera þeir? Hver er munurinn á þeim?
(lágmark 50 orð). (0.5%)

   Apache er mjög öflugt, hefur almennt séð meiri stuðning og stærra community.  
   Nginx er light-weight og er auðveldara í uppsetningu. Apache og Nginx eru  
   svokölluð "HTTP web server software". Það er hugbúnaður sem fer á servera/tölvur  
   til að búa til "Web server" (vefþjónn á íslensku). "Web server" processar http  
   requests fyrir síðurnar sem hann geymir og sér svo um að senda rétta síðu til  
   browsersins sem senti requestið. Server sem er bara með HTTP web server software  
   kallast "Static web server" og getur bara þjónað static content. Þú þarft að bæta  
   við meiri hugbúnað, yfirleitt application server og database, til að þjóna dynamic  
   content. Ég mun nota Nginx því það er hraðara.  


3. Eftirfarandi application servers (ásamt fleirum) er hægt að nota fyrir python á server. Berðu
þá saman (kosti og galla) og útskýrðu nánar tilgang þeirra. (lágmark 100 orð). (1%)


   1. Common Gateway Interface (CGI)  
      CGI er interface sem segir vefþjóninum hvernig á að senda til og ná í gögn frá application.  

      Kostir:  
      * virkar með mörg tungumál  
      * Virkar með næstum öllum vef serverum  
      * einfalt í uppsetningu  

      Gallar:  
      * Runnar nýjan python interpreter fyrir hvert einasta request sem er ekki gott ef þú ert með high-traffic síðu.  

   2. mod_python  
      mod_python er Apache HTTP server module sem bætir python við serverinn sjálfan þannig að þú getur breytt og bætt  
      einhverju við Apache með python. Þú getur búið til WSGI application með wrappers.  

      Kostir:  
      * Þú getur breytt og bætt við Apache.  

      Gallar:
      * Úrelt  
      * Virkar bara á Apache  
      * Flóknara í uppsetningu  
      * Notar caching til að executa skrár sem þýðir að ef þú breytir einhverjum skrám þá þarftu að restarta serverinum.    

   3. FastCgi and SCGI  
      FastCgi og SCGI voru tilraunir til að bæta hraðan á CGI. SCGI er einfaldara í innleiðingu en FastCGI er hraðara.  

      FastCGI:  

      Kostir:  
      * hratt  
      * virkar með mörgum tungumálum  
      * meira support á netinu heldur en SCGI  

      Gallar:
      * Flóknara en að nota mod_wsgi eða uWSGI fyrir python.  

      SCGI:  

      Kostir:  
      * einfaldara í uppsetningu en FastCGI og CGI  
      * virkar með mörgum tungumálum  

      Gallar:  
      * Ekki eins mikill stuðningur/community á netinu og FastCGI  
      * Ekki eins hratt og FastCGI  
      * Flóknara en að nota mod_wsgi eða uWSGI fyrir python.  


   4. mod_wsgi  
      Mod_wsgi var búið til þess að einfalda gateway interface-ið fyrir python web applications á Apache web server. 
 
      Kostir:  
      * Einfalt í uppsetningu fyrir python  
      * Hratt  
      * mikið notað  

      Gallar:  
      * Virkar bara fyrir Apache server  
      * Virkar bara fyrir python  


   5. Gunicorn  
      Gunicorn er  WSGI http server sem er búinn til fyrir python. Hann virkar á bæði Nginx og Apache.  

      Kostir:  
      * Mjög einfalt í uppsetningu  
      * Virkar fyrir Nginx og Apache.  

      Gallar:  
      * Virkar bara fyrir python applications.  
      

   6. uWSGI  
      Er mjög actively developed Gateway Interface. Það virkar hálfpartinn fyrir nokkur tungumál en er langstöðugast   
      fyrir python.  

      Kostir:  
      * Mjög stable fyrir python  
      * Virkar vel með Nginx  
      * Mjög actively developed  

      Gallar:  
      * Virkar ekki eins vel með öðrum http serverum en Nginx.  
      * Virkar ekki vel með öðrum tungumálum en python.  

4. Útskýrðu ferlið og tengsl milli Ubuntu, vefþjóni og application server útfrá request/respone
frá biðlara (client) (lágmark 50 orð og skýringamynd) (0.5%)


5. Hvað er pip og tilgangur þess? (0.5%)

   pip er svokallað "Package management system" og er notað í gegnum cmd/terminal. Það er notað til að niðurhala python 
   pökkum.


6. Hver er helsti munurinn á http 1.1 og http 2.0 (0.5%)

   HTTP 2.0 beiðnir eru í binary í staðin fyrir texta og það getur sinnt öllum requests sem eru send á server í einu (í 
   staðin fyrir t.d. bara 1 eða nokkur í einu sem gat verið vandamál, sérstaklega með stór requests þar sem þau gátu 
   stoppað önnur request).




7. Hvað er SSH og SSH key. Hvenær er heppilegt að nota SSH key? (0.5%)

   SSH, eða Secure Socket Shell, er protocol til að komast inn á tölvur remotely.  
   SSH Key er hálfgert lykilorð en það er aldrei sent í gegnum network þegar þú loggar þig inn vegna þess að key-ið er  
   staðfest locally. Það þýðir að jafnvel þótt að einhver væri að "hlusta" á networkið sem lykilorðið fer í gegnum, þá mun  
   hann ekki geta séð hvað SSH key-ið er. Það er mjög hentugt þegar þú vilt komast á remote tölvu frá einhverri  
   tölvu/network sem þú treystir ekki.  

8. Hvað er ,,two-factor authentication" Komdu með dæmi og kosti og galla. (0.5%)

   Two factor authentication er þegar notandi þarf að gefa upp tvær mismunandi öryggiss-upplýsingar til að fá aðgang að 
   einhverju.

   Dæmi:
   Notandi virkir two-factor authentication fyrir accountið "Raggi123" á ákveðinni vefsíðu.
   Hann skrifar rétt notendanafn og lykilorð fyrir "Raggi123" á vefsíðunni (authentication 1).
   Svo tekur vefsíðan hann á aðra síðu sem segir að hann þarf að slá inn öryggiskóða til komast inn á accountið 
   "Raggi123". Svo fær hann sent sms í símann sinn sem er inniheldur öryggisskóðann. Hann slær inn öryggiskóðann á 
   vefsíðunni og kemst inn á "raggi123" (authentication 2).

   Kostir:
   * Meira öryggi

   Gallar:
   * Meira vesen

9. Hvað er IPv6, skiptir það einhverju máli? kostir og gallar. (0.5%)

   IPv6, eða Internet Protocol Version 6, er nýjasta gerðin af IP tölum. IPv4 tölur eru 32 bita á meðan IPv6 eru 128 bita 
   sem þýðir að það eru margfalt fleiri ip tölur fyrir IPv6. Við þurfum IPv6 því heimurinn er að renna úr IPv4 tölum.

   Kostir:
   * Miklu Fleiri IP tölur
   * Öruggara

   Gallar:
   * Flóknari ip tölur



10. Settu upp flask á Ubuntu 16.04 á Digital Ocean. Skrifaðu nafnið þitt með python, html og css
í rauðum lit. (5%)

   http://138.68.172.49/  