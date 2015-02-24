Karin has been working on implementing a translation tool for PubAnnotation JSON -> Open Annotation. It is being implemented in Java using the Sesame API.

Here is a sample input/output, reflecting the current status.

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

Issues:
* Not correctly using prefixes for namespaces [technical issue]
* Got Named Graphs working but the order/organization is a little funny [technical issue]
* Working on relations -- somewhat tricky because I want to change the semantics of how events are represented as compared to PubAnnotation (because PubAnnotation annotates the trigger word of an event alone as the event) [modelling issue]
* Integration with NanoPublications pending [modelling issue]