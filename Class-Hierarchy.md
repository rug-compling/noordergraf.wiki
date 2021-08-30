**Vet** is klasse (type) <br>
*Cursief* is eigenschap met bereik achter de pijl

 * **Class**
     * *:name* → `xsd:string`
     * **Entity**
         * **Person**
         * **Organisation**
         * **Location**
     * **Person**
         * **Male**
         * **Female**
     * **Location**
         * **Country**
         * **State**
         * **City**
         * **Town**
     * **Role**
         * **Family**
         * **Occupation**
     * **Geo**
         * *:geo* → `geo:Point`
         * *:nd* → `ll:`
         * **Place**
             * *:geoCode* → `gn:featureCode`
             * *:geoMap* →  `gn:locationMap`
             * *:geoFeature* → `gn:Feature`
         * **Site**
             * *:address* → `schema:PostalAddress`
         * **Photo**
             * *:file* → `xsd:string`
             * *dcterms:creator* → IRI of `xsd:string`
             * *dcterms:license* → IRI of `xsd:string`
             * *dcterms:date* → `xsd:dateTime`
