
* generovaní OAI DC - nechat, myslím, že se nikde nepoužívá, ale řešil bych to až po updatu [tady](https://dspace.cuni.cz/oai/request?verb=ListRecords&metadataPrefix=dc_transport)
`dspace/config/crosswalks/oai/metadataFormats/dc_transport.xsl`

* generovaniOAI Citace.com [ověření](https://dspace.cuni.cz/oai/request?verb=ListRecords&metadataPrefix=oai_dc_citations)
`dspace/config/crosswalks/oai/metadataFormats/oai_dc_citations.xsl`

* [uk_nusl](https://dspace.cuni.cz/oai/request?verb=ListRecords&metadataPrefix=uk_nusl)
`dspace/config/crosswalks/oai/metadataFormats/uk_nusl.xsl

* překlady slovník - funkčnost je nutné ověřit na různých místech - https://dspace.cuni.cz, v jednotlivých sbírkách ([např.](https://dspace.cuni.cz/handle/20.500.11956/1895] a také [na](https://dspace.cuni.cz/discover?query=&submit=]) (překlady se používají i v "Advanced filters". Ověření funkčnosti je jednoduché - místo srozumitelného popisku se ukáže pouze kód příslušného odkazu do slovníku (tzn. kód je někde v šabloně uveden, ale ve slovníku není. Kód má například tvar xmlui.ArtifactToplinks.Navigationhead.all_of_dspace_habilitation
`dspace/modules/xmlui/src/main/webapp/i18n/*`

* funkčnost je možné uvěřit na https://dspace.cuni.cz nebo v rámci jednotlivých sbírek, například https://dspace.cuni.cz/handle/20.500.11956/1895
`dspace/modules/xmlui-mirage2/src/main/webapp/themes/ukuk_theme/

* Fix in 6.0
`dspace/modules/additions/src/main/java/org/dspace/app/itemupdate/ItemArchive.java`


* scholar př <meta name="DC.contributor" content="Štípek, Stanislav" /> v view-source:https://dspace.cuni.cz/handle/20.500.11956/108658
`dspace/config/crosswalks/google-metadata.properties`

*  ověření: při vytváření nového objektu pomocí uživatelského rozhraní ve sbírkách "Habilitační práce" a "Open Acess časopisy"
`dspace/config/input-forms.xml`

*  lze ověřit: při vytváření nového objektu v DSpace - v rámci kroku "Nahrání souboru" by mělo být defaultně možné u souboru nastavit datum embarga
`dspace/config/item-submission.xml`

* ověření: autentizace přes Shibboleth nefunguje
`dspace/config/modules/authentication-shibboleth.cfg 

* ověření: otentizace přes Shibboleth není v nabídce při kliknutí na tlačítko "Přihlásit"
`dspace/config/modules/authentication.cfg  


* možnost ověření: hodnota Identifier musí mít podobu "oai:dspace.cuni.cz:20.500.11956/[some-id]": viz https://dspace.cuni.cz/oai/nusl?verb=ListIdentifiers&metadataPrefix=oai_dc
`dspace/config/modules/oai.cfg`


* uvodní stránka - obsahuje úpravu, která přidává vyhledávací pole na úvodní stránku - ověření funkčnosti: vyhledávací pole se zobrazuje na úvodní stránce
`dspace/config/news-xmlui.xml`

* rozhraní - možnost ověření: nezobrazuje se přizpůsobené uživatelské rozhraní DSpace v barvách UK
`dspace/config/xmlui.xconf`


