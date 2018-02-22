# Vocal Examples #
### Prefix ###
The following list map different ontologies to the prefix used to refere to them. 
~~~
: <http://www.example.org/vocals/examples#>
owl: <http://www.w3.org/2002/07/owl#>
rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
xml: <http://www.w3.org/XML/1998/namespace>
xsd: <http://www.w3.org/2001/XMLSchema#>
rdfs: <http://www.w3.org/2000/01/rdf-schema#>
vocals: <http://w3id.org/rsp/vocals#>
vprov: <http://w3id.org/rsp/vocals-prov#>
vsd: <http://w3id.org/rsp/vocals-sd#>
dcat: <http://www.w3.org/ns/dcat>
time: <http://www.w3.org/2006/time#>
frmt: <http://www.w3.org/ns/formats/>
prov: <http://www.w3.org/ns/prov#>
~~~
## 1- Using VoCaLS Core(vocals) to describe RDF Stream ##
The following block of code shows how could VoCaLS Core module be used to provide metadata about the stream and different endpoints available for consumption.

In this example, VoCaLS Core module is used to descirbe `:MilanTrafficStream`, an RDF  stream that is derived from other streams produced by traffic sensors spread around the city.
`:MilanTrafficStreamDescriptor` is a document holding metadata describing `:MilanTrafficStream`, continously updated as the stream changes.

Avaialble endpoints can be attached to streams using `vocals:hasEndpoint` to reference `vocals:StreamEndpoint`, where each `vocals:StreamEndpoint` is equivalent to a `vocals:StreamDistribution` and can have different properties 
~~~Turtle
:MilanTrafficStreamDescriptor a vocals:StreamDescriptor , vsd:CatalogService ;
	dcat:dataset :MilanTrafficStream .

:MilanTrafficStream a vocals:RDFStream ;
	dct:title "Milan Traffic Stream"^^xsd:string ;
	dct:description "Aggregated stream of different streams produced by traffic sesnors spread around Milan"^^xsd:string ;
    dct:publisher :TrafficStreamPublisher ;
    dcat:landingPage <https://example.org/traffic/milan/> ;
	vocals:hasEndpoint :MilanTrafficStreamEndpoint .

:MilanTrafficStreamEndpoint a vocals:StreamEndpoint ;
	dct:title "Milan Traffic Stream Endpoint"^^xsd:string ;
	dct:description "Streaming endpoint to consume Milan Traffic Stream via websocket"^^xsd:string ;
	dct:license <https://creativecommons.org/licenses/by-nc/4.0/> ;
	dct:format frmt:JSON-LD ;
	dcat:accessURL "ws://example.org/traffic/milan".
~~~
As illustrated in the previous code listing, the following questions can be easily answered:
- What is the identifier/address of a stream?
~~~SPARQL
SELECT ?stream
WHERE { 
    ?stream a vocals:Stream .
}
~~~

- Which are the alternative channels to access the stream?
~~~SPARQL
SELECT ?endpoint
WHERE { 
    ?stream a vocals:Stream ; vocals:hasEndpoint ?endpoint .
    FILTER(?stream = :MilanTrafficStream)
}
~~~
- Who created, maintains and/or publishes the stream?
~~~SPARQL
SELECT ?publisher 
WHERE { 
    ?stream a vocals:Stream ; dct:publisher ?publisher .
    FILTER(?stream = :MilanTrafficStream)
}
~~~

## 2- Using VoCaLS Provenance(vprov) to track the provenance of an RDF Stream 
Back to our Milan traffic stream, the following listing shows and provide a good description of how the `:MilanTafficStream` was created and how does it evolove.

 `:MilanTafficStream` is constructed by aggregation different streams produced by traffic sensors spread around the city, the process of is represented as a `vprov:Task`, which contains a sequence of `vprov:Operator`s. 
 More in details, the `:AggregationTask` consist of sequence `vprov:Operator`s:
 (i)`:WindowOp1` and `:WindowOp2` representing operators producing the windows on smaller stream, producing a couple of windows `:W1` & `:W2`, then (ii) `:AlgebraicOp` is applied to both windows producing a `vocals:FiniteStatePartition` which is then fed to (iii) `:R2SOp` to produce the stream.  
~~~TURTLE
:CentraleTrafficStream a vocals:RDFStream .
:CardornaTrafficStream a vocals:RDFStream .
:AggregationTask a vprov:Task ;
	vprov:contains  :WindowOp1 ;
	vprov:contains  :WindowOp2 ;
	vprov:contains  :AlgebraicOp ;
	vprov:hasOutput :MilanTafficStream .
:WindowOp1 a vprov:S2ROperator ;
	prov:uses :CentraleTrafficStream ;
	vprov:hasStep  "2" ;
	vprov:hasStartingTime :instant1 ;
	vprov:hasUnit time:unitMinute . 
:WindowOp2 a vprov:S2ROperator ;
	prov:uses :CardornaTrafficStream ;
	vprov:hasStep  "2" ;
	vprov:hasStartingTime :instant1 ;
	vprov:hasUnit time:unitMinute . 
:AlgebraicOp a vprov:R2ROperator ;
	prov:uses :W1 ;
	prov:uses :W2 ;
	vprov:precededBy :WindowOp1 ;
	vprov:precededBy :WindowOp2 .
:instant1 a time:Instant .
:instant2 a time:Instant .
:W1 a vsd:Window ; 
	prov:wasGeneratedBy :WindowOp1 ;
	vsd:namedGraph :G11 , :G12 ;
	vsd:startedAt :instant1 ;
	vsd:endedAt :instant2 . 
:W2 a vsd:Window ; 
	prov:wasGeneratedBy :WindowOp2 ;
	vsd:namedGraph :G21 , :G22 ;
	vsd:startedAt :instant1 ;
	vsd:endedAt :instant2 . 
:R1 a vocals:FiniteStatePartition ;
	prov:wasGeneratedBy :AlgebraicOp .
:R2SOp a vprov:R2sOperator ; 
	prov:uses :R1  ;
	vprov:precededBy :AlgebraicOp .
:MilanTafficStream a vocals:RDFStream ;
	prov:wasGeneratedBy :R2SOp .
~~~
This listing shows, which streams where used to derive `:MilanTafficStream`, which operators where used to process `:CentraleTrafficStream` and `:CardornaTrafficStream`

With VoCaLS Provenance modules, we can answer questions about the provenance of the stream, such as
- How can we describe the process that generated stream?
~~~SPARQL
SELECT ?task ?operator 
WHERE { 
    ?stream a vocals:Stream .
    ?task a vprov:Task; vprov:hasOutput ?stream ; vprov:contains ?operator.
    FILTER(?stream = :MilanTrafficStream)
}
~~~
- How can we describe the process that generated stream windows?
~~~SPARQL
SELECT ?window ?operator 
WHERE { 
    ?window a vsd:Window ; prov:wasGeneratedBy ?operator .
    ?operator a vprov:WindowOperator .
    FILTER(?window = :w1)
}
~~~

- Which datasets or streams were used to derive the stream?
~~~SPARQL
SELECT ?ds  
WHERE { 
    ?task a vprov:Task; vprov:hasOutput ?stream ; vprov:contains ?operator.
    ?operator prov:uses ?ds .
    FILTER(?stream = :MilanTrafficStream)
}
~~~
## 2- Using VoCaLS Service Descriptor(vsd) to describe service an RDF Stream 

- How frequently is the stream content produced?
- Where is located the vocabulary describing the stream content?
- Where can I access the real-time stream?
- Where can I access the stream as a static dataset?
- Where can I access the history of the historical stream as a static dataset?
- Where can I access the stream starting from a point in the past?
