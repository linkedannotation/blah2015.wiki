Karin has been working on implementing a translation tool for PubAnnotation JSON -> Open Annotation. It is being implemented in Java using the Sesame API.


Issues:
* Not correctly using prefixes for namespaces [technical issue]
* Got Named Graphs working but the order/organization of the output statements is a little funny [technical issue]
* The modelling of relations is not right ... still working on it. [modelling issue]
* Integration with NanoPublications pending [modelling issue]

Here is a sample input/output for entities, reflecting the current status.

Input (with "text" removed for ease of reading):
~~~sparql
{"target":"http://pubannotation.org/docs/sourcedb/PMC/sourceid/48141/divs/9",
"project":"http://pubannotation.org/projects/BioHackathon%202014",
"denotations":[{"id":"T1","span":{"begin":28,"end":40},"obj":"cellular_component_new_Instance_10259"},
{"id":"T2","span":{"begin":45,"end":57},"obj":"cellular_component_new_Instance_10266"},
{"id":"T3","span":{"begin":156,"end":168},"obj":"cellular_component_new_Instance_10271"},
{"id":"T4","span":{"begin":315,"end":327},"obj":"cellular_component_new_Instance_10276"}]}
~~~

Output:
~~~sparql

{
	<http://pubannotation.org/PMC-48141-9-Ann-1> a <http://www.w3.org/ns/oa#annotation> ;
		<http://www.w3.org/ns/oa#serializedBy> <http://pubannotation.org> ;
		<http://www.w3.org/ns/oa#motivatedBy> <http://www.w3.org/ns/oa#tagging> .
	
	<http://pubannotation.org/PMC-48141-9-S28-40> a <http://www.w3.org/ns/oa#TextPositionSelector> ;
		<http://www.w3.org/ns/oa#start> "28"^^<http://www.w3.org/2001/XMLSchema#int> ;
		<http://www.w3.org/ns/oa#end> "40"^^<http://www.w3.org/2001/XMLSchema#int> .
	
	<http://pubannotation.org/PMC-48141-9-SR1> a <http://www.w3.org/ns/oa#SpecificResource> ;
		<http://www.w3.org/ns/oa#hasSource> <http://pubannotation.org/docs/sourcedb/PMC/sourceid/48141/divs/9.txt> ;
		<http://www.w3.org/ns/oa#hasSelector> <http://pubannotation.org/PMC-48141-9-S28-40> .
	
	<http://pubannotation.org/PMC-48141-9-Ann-1> <http://www.w3.org/ns/oa#hasTarget> <http://pubannotation.org/PMC-48141-9-SR1> .
}

<http://pubannotation.org/PMC-48141-9-T1> {
	<http://pubannotation.org/PMC-48141-9-SR1> <http://semanticscience.org/resource/refers-to> <http://bionlp.dbcls.jp/ontology/geniatask.owl#cellular_component_new_Instance_10259> .
}

{
	<http://pubannotation.org/PMC-48141-9-Ann-1> <http://www.w3.org/ns/oa#hasBody> <http://pubannotation.org/PMC-48141-9-T1> .
	
	<http://pubannotation.org/PMC-48141-9-Ann-2> a <http://www.w3.org/ns/oa#annotation> ;
		<http://www.w3.org/ns/oa#serializedBy> <http://pubannotation.org> ;
		<http://www.w3.org/ns/oa#motivatedBy> <http://www.w3.org/ns/oa#tagging> .
	
	<http://pubannotation.org/PMC-48141-9-S45-57> a <http://www.w3.org/ns/oa#TextPositionSelector> ;
		<http://www.w3.org/ns/oa#start> "45"^^<http://www.w3.org/2001/XMLSchema#int> ;
		<http://www.w3.org/ns/oa#end> "57"^^<http://www.w3.org/2001/XMLSchema#int> .
	
	<http://pubannotation.org/PMC-48141-9-SR2> a <http://www.w3.org/ns/oa#SpecificResource> ;
		<http://www.w3.org/ns/oa#hasSource> <http://pubannotation.org/docs/sourcedb/PMC/sourceid/48141/divs/9.txt> ;
		<http://www.w3.org/ns/oa#hasSelector> <http://pubannotation.org/PMC-48141-9-S45-57> .
	
	<http://pubannotation.org/PMC-48141-9-Ann-2> <http://www.w3.org/ns/oa#hasTarget> <http://pubannotation.org/PMC-48141-9-SR2> .
}

<http://pubannotation.org/PMC-48141-9-T2> {
	<http://pubannotation.org/PMC-48141-9-SR2> <http://semanticscience.org/resource/refers-to> <http://bionlp.dbcls.jp/ontology/geniatask.owl#cellular_component_new_Instance_10266> .
}

{
	<http://pubannotation.org/PMC-48141-9-Ann-2> <http://www.w3.org/ns/oa#hasBody> <http://pubannotation.org/PMC-48141-9-T2> .
	
	<http://pubannotation.org/PMC-48141-9-Ann-3> a <http://www.w3.org/ns/oa#annotation> ;
		<http://www.w3.org/ns/oa#serializedBy> <http://pubannotation.org> ;
		<http://www.w3.org/ns/oa#motivatedBy> <http://www.w3.org/ns/oa#tagging> .
	
	<http://pubannotation.org/PMC-48141-9-S156-168> a <http://www.w3.org/ns/oa#TextPositionSelector> ;
		<http://www.w3.org/ns/oa#start> "156"^^<http://www.w3.org/2001/XMLSchema#int> ;
		<http://www.w3.org/ns/oa#end> "168"^^<http://www.w3.org/2001/XMLSchema#int> .
	
	<http://pubannotation.org/PMC-48141-9-SR3> a <http://www.w3.org/ns/oa#SpecificResource> ;
		<http://www.w3.org/ns/oa#hasSource> <http://pubannotation.org/docs/sourcedb/PMC/sourceid/48141/divs/9.txt> ;
		<http://www.w3.org/ns/oa#hasSelector> <http://pubannotation.org/PMC-48141-9-S156-168> .
	
	<http://pubannotation.org/PMC-48141-9-Ann-3> <http://www.w3.org/ns/oa#hasTarget> <http://pubannotation.org/PMC-48141-9-SR3> .
}

<http://pubannotation.org/PMC-48141-9-T3> {
	<http://pubannotation.org/PMC-48141-9-SR3> <http://semanticscience.org/resource/refers-to> <http://bionlp.dbcls.jp/ontology/geniatask.owl#cellular_component_new_Instance_10271> .
}

{
	<http://pubannotation.org/PMC-48141-9-Ann-3> <http://www.w3.org/ns/oa#hasBody> <http://pubannotation.org/PMC-48141-9-T3> .
	
	<http://pubannotation.org/PMC-48141-9-Ann-4> a <http://www.w3.org/ns/oa#annotation> ;
		<http://www.w3.org/ns/oa#serializedBy> <http://pubannotation.org> ;
		<http://www.w3.org/ns/oa#motivatedBy> <http://www.w3.org/ns/oa#tagging> .
	
	<http://pubannotation.org/PMC-48141-9-S315-327> a <http://www.w3.org/ns/oa#TextPositionSelector> ;
		<http://www.w3.org/ns/oa#start> "315"^^<http://www.w3.org/2001/XMLSchema#int> ;
		<http://www.w3.org/ns/oa#end> "327"^^<http://www.w3.org/2001/XMLSchema#int> .
	
	<http://pubannotation.org/PMC-48141-9-SR4> a <http://www.w3.org/ns/oa#SpecificResource> ;
		<http://www.w3.org/ns/oa#hasSource> <http://pubannotation.org/docs/sourcedb/PMC/sourceid/48141/divs/9.txt> ;
		<http://www.w3.org/ns/oa#hasSelector> <http://pubannotation.org/PMC-48141-9-S315-327> .
	
	<http://pubannotation.org/PMC-48141-9-Ann-4> <http://www.w3.org/ns/oa#hasTarget> <http://pubannotation.org/PMC-48141-9-SR4> .
}

<http://pubannotation.org/PMC-48141-9-T4> {
	<http://pubannotation.org/PMC-48141-9-SR4> <http://semanticscience.org/resource/refers-to> <http://bionlp.dbcls.jp/ontology/geniatask.owl#cellular_component_new_Instance_10276> .
}

{
	<http://pubannotation.org/PMC-48141-9-Ann-4> <http://www.w3.org/ns/oa#hasBody> <http://pubannotation.org/PMC-48141-9-T4> .
}

~~~

Here is a sample input/output (in JSON-LD) for entities and relations:

~~~sparql
{
   "text": "IRF-4 expression in CML may be induced by IFN-α therapy",
   "denotations": [
      {"id": "T1", "span": {"begin": 0, "end": 5}, "obj": "Protein"},
      {"id": "T2", "span": {"begin": 42, "end": 47}, "obj": "Protein"},
      {"id": "E1", "span": {"begin": 6, "end": 16}, "obj": "Expression"},
      {"id": "E2", "span": {"begin": 31, "end": 38}, "obj": "Regulation"}
   ],
   "relations": [
      {"id": "R2", "subj": "E1", "pred": "themeOf", "obj": "E2"},
      {"id": "R3", "subj": "T2", "pred": "causeOf", "obj": "E2"}
   ]
}
~~~

~~~sparql
[ {
  "@id" : "http://pubannotation.org/Doc-Ann-1",
  "@type" : [ "http://www.w3.org/ns/oa#annotation" ],
  "http://www.w3.org/ns/oa#hasBody" : [ {
    "@id" : "http://pubannotation.org/Doc-T1"
  } ],
  "http://www.w3.org/ns/oa#hasTarget" : [ {
    "@id" : "http://pubannotation.org/Doc-SR1"
  } ],
  "http://www.w3.org/ns/oa#motivatedBy" : [ {
    "@id" : "http://www.w3.org/ns/oa#tagging"
  } ],
  "http://www.w3.org/ns/oa#serializedBy" : [ {
    "@id" : "http://pubannotation.org"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-Ann-2",
  "@type" : [ "http://www.w3.org/ns/oa#annotation" ],
  "http://www.w3.org/ns/oa#hasBody" : [ {
    "@id" : "http://pubannotation.org/Doc-T2"
  } ],
  "http://www.w3.org/ns/oa#hasTarget" : [ {
    "@id" : "http://pubannotation.org/Doc-SR2"
  } ],
  "http://www.w3.org/ns/oa#motivatedBy" : [ {
    "@id" : "http://www.w3.org/ns/oa#tagging"
  } ],
  "http://www.w3.org/ns/oa#serializedBy" : [ {
    "@id" : "http://pubannotation.org"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-Ann-3",
  "@type" : [ "http://www.w3.org/ns/oa#annotation" ],
  "http://www.w3.org/ns/oa#hasBody" : [ {
    "@id" : "http://pubannotation.org/Doc-E1"
  } ],
  "http://www.w3.org/ns/oa#hasTarget" : [ {
    "@id" : "http://pubannotation.org/Doc-SR3"
  } ],
  "http://www.w3.org/ns/oa#motivatedBy" : [ {
    "@id" : "http://www.w3.org/ns/oa#tagging"
  } ],
  "http://www.w3.org/ns/oa#serializedBy" : [ {
    "@id" : "http://pubannotation.org"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-Ann-4",
  "@type" : [ "http://www.w3.org/ns/oa#annotation" ],
  "http://www.w3.org/ns/oa#hasBody" : [ {
    "@id" : "http://pubannotation.org/Doc-E2"
  } ],
  "http://www.w3.org/ns/oa#hasTarget" : [ {
    "@id" : "http://pubannotation.org/Doc-SR4"
  } ],
  "http://www.w3.org/ns/oa#motivatedBy" : [ {
    "@id" : "http://www.w3.org/ns/oa#tagging"
  } ],
  "http://www.w3.org/ns/oa#serializedBy" : [ {
    "@id" : "http://pubannotation.org"
  } ]
}, {
  "@graph" : [ {
    "@id" : "http://pubannotation.org/Doc-SR3",
    "http://semanticscience.org/resource/refers-to" : [ {
      "@id" : "http://bionlp.dbcls.jp/ontology/geniatask.owl#Expression"
    } ]
  } ],
  "@id" : "http://pubannotation.org/Doc-E1"
}, {
  "@graph" : [ {
    "@id" : "http://pubannotation.org/Doc-SR4",
    "http://semanticscience.org/resource/refers-to" : [ {
      "@id" : "http://bionlp.dbcls.jp/ontology/geniatask.owl#Regulation"
    } ]
  } ],
  "@id" : "http://pubannotation.org/Doc-E2"
}, {
  "@graph" : [ {
    "@id" : "http://pubannotation.org/Doc-E1",
    "http://bionlp.dbcls.jp/ontology/geniatask.owl#themeOf" : [ {
      "@id" : "http://pubannotation.org/Doc-E2"
    } ]
  } ],
  "@id" : "http://pubannotation.org/Doc-R2"
}, {
  "@graph" : [ {
    "@id" : "http://pubannotation.org/Doc-T2",
    "http://bionlp.dbcls.jp/ontology/geniatask.owl#causeOf" : [ {
      "@id" : "http://pubannotation.org/Doc-E2"
    } ]
  } ],
  "@id" : "http://pubannotation.org/Doc-R3"
}, {
  "@id" : "http://pubannotation.org/Doc-S0-5",
  "@type" : [ "http://www.w3.org/ns/oa#TextPositionSelector" ],
  "http://www.w3.org/ns/oa#end" : [ {
    "@type" : "http://www.w3.org/2001/XMLSchema#int",
    "@value" : "5"
  } ],
  "http://www.w3.org/ns/oa#start" : [ {
    "@type" : "http://www.w3.org/2001/XMLSchema#int",
    "@value" : "0"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-S31-38",
  "@type" : [ "http://www.w3.org/ns/oa#TextPositionSelector" ],
  "http://www.w3.org/ns/oa#end" : [ {
    "@type" : "http://www.w3.org/2001/XMLSchema#int",
    "@value" : "38"
  } ],
  "http://www.w3.org/ns/oa#start" : [ {
    "@type" : "http://www.w3.org/2001/XMLSchema#int",
    "@value" : "31"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-S42-47",
  "@type" : [ "http://www.w3.org/ns/oa#TextPositionSelector" ],
  "http://www.w3.org/ns/oa#end" : [ {
    "@type" : "http://www.w3.org/2001/XMLSchema#int",
    "@value" : "47"
  } ],
  "http://www.w3.org/ns/oa#start" : [ {
    "@type" : "http://www.w3.org/2001/XMLSchema#int",
    "@value" : "42"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-S6-16",
  "@type" : [ "http://www.w3.org/ns/oa#TextPositionSelector" ],
  "http://www.w3.org/ns/oa#end" : [ {
    "@type" : "http://www.w3.org/2001/XMLSchema#int",
    "@value" : "16"
  } ],
  "http://www.w3.org/ns/oa#start" : [ {
    "@type" : "http://www.w3.org/2001/XMLSchema#int",
    "@value" : "6"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-SR1",
  "@type" : [ "http://www.w3.org/ns/oa#SpecificResource" ],
  "http://www.w3.org/ns/oa#hasSelector" : [ {
    "@id" : "http://pubannotation.org/Doc-S0-5"
  } ],
  "http://www.w3.org/ns/oa#hasSource" : [ {
    "@id" : "http://doc.txt"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-SR2",
  "@type" : [ "http://www.w3.org/ns/oa#SpecificResource" ],
  "http://www.w3.org/ns/oa#hasSelector" : [ {
    "@id" : "http://pubannotation.org/Doc-S42-47"
  } ],
  "http://www.w3.org/ns/oa#hasSource" : [ {
    "@id" : "http://doc.txt"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-SR3",
  "@type" : [ "http://www.w3.org/ns/oa#SpecificResource" ],
  "http://www.w3.org/ns/oa#hasSelector" : [ {
    "@id" : "http://pubannotation.org/Doc-S6-16"
  } ],
  "http://www.w3.org/ns/oa#hasSource" : [ {
    "@id" : "http://doc.txt"
  } ]
}, {
  "@id" : "http://pubannotation.org/Doc-SR4",
  "@type" : [ "http://www.w3.org/ns/oa#SpecificResource" ],
  "http://www.w3.org/ns/oa#hasSelector" : [ {
    "@id" : "http://pubannotation.org/Doc-S31-38"
  } ],
  "http://www.w3.org/ns/oa#hasSource" : [ {
    "@id" : "http://doc.txt"
  } ]
}, {
  "@graph" : [ {
    "@id" : "http://pubannotation.org/Doc-SR1",
    "http://semanticscience.org/resource/refers-to" : [ {
      "@id" : "http://bionlp.dbcls.jp/ontology/geniatask.owl#Protein"
    } ]
  } ],
  "@id" : "http://pubannotation.org/Doc-T1"
}, {
  "@graph" : [ {
    "@id" : "http://pubannotation.org/Doc-SR2",
    "http://semanticscience.org/resource/refers-to" : [ {
      "@id" : "http://bionlp.dbcls.jp/ontology/geniatask.owl#Protein"
    } ]
  } ],
  "@id" : "http://pubannotation.org/Doc-T2"
} ]
~~~