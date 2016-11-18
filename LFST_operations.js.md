## General
These are the proposed functions that will allow operations to be done on the users LFST.


Working   | untested |
--------- | ------

## Functions 
Function name | elements | function | working
------------- | -------- | -------- | -------
insert_into_OutputKnowledgeItems | doc | inserts passed object into OutputKnowledgeItems | ?
insert_into_inputKnowledgeItems | doc | inserts passed object into inputKnowledgeItems | ?
insert_into_learningState | doc | inserts passed object into learningState | ?
insert_into_stateTransition | doc | inserts passed object into stateTransition | ?
insert_into_outputReccomendations | doc | inserts passed object into outputReccomendations | ?
get_OutputKnowledgeItems | callback(error, OutputKnowledgeItems) | returns OutputKnowledgeItems from LFST document | ?
get_inputKnowledgeItems | callback(error, inputKnowledgeItems) | returns inputKnowledgeItems from LFST document | ?
get_learningState | callback(error, learningState) | returns learningState from LFST document | ?
get_stateTransition | callback(error, stateTransition) | returns stateTransition from LFST document | ?
get_outputReccomendations | callback(error, outputReccomendations) | returns outputReccomendations from LFST document | ?
write_to_LFST | section, data |section = outputReccomendations, or inputKnowledgeItems, or etc. data = data to be Inserted. Writes new LFST to document. | ?



## Future
- [ ] test