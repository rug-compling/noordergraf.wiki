**Vet** is klasse (type) <br>
*Cursief* is eigenschap met bereik achter de pijl

 * **Class**
     * *:name* → `xsd:string`
     * **person**
         * **male**
         * **female**
     * **GeoClass**
         * *:geo* → `geo:Point`
         * *:nd* → `<http://franz.com/ns/allegrograph/5.0/geo/nd#_lat_la_-9.+1_+9.+1_+1.-4_+1.-3_lon_lo_-1.8+2_+1.8+2_+1.-4>`
         * **place**
             * *:geoCode* → `geonames:featureCode`
             * *:geoMap* →  `geonames:locationMap`
             * *:geoFeature* → `genoames:Feature`
         * **site**
             * *:address* → `schema:PostalAddress`
         * **photo**
             * *:file* → `xsd:string`
             * *dcterms:creator* → IRI of `xsd:string`
             * *dcterms:license* → IRI of `xsd:string`
             * *dcterms:date* → `xsd:dateTime`
