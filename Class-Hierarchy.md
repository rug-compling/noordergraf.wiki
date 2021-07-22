**Vet** is klasse (type) <br>
*Cursief* is eigenschap met bereik achter de pijl

 * **Class**
     * *:name* → `xsd:string`
     * **person**
         * **male**
         * **female**
     * **GeoClass**
         * *:geo* → `geo:Point`
         * *:nd* → `ll:`
         * **place**
             * *:geoCode* → `gn:featureCode`
             * *:geoMap* →  `gn:locationMap`
             * *:geoFeature* → `gn:Feature`
         * **site**
             * *:address* → `schema:PostalAddress`
         * **photo**
             * *:file* → `xsd:string`
             * *dcterms:creator* → IRI of `xsd:string`
             * *dcterms:license* → IRI of `xsd:string`
             * *dcterms:date* → `xsd:dateTime`
