## General

Gets the ID's of inputKnowledgeItem, the next learningState, and OutputKnowledgeItem. Puts the IDs into a JavaScript object. Object is then given a key and put into a hashtable.

Working   | Yes |
--------- | ------

## Functions 
Function name | elements | function
------------- | -------- | --------
doc_call | [recommendation_object](https://github.com/KurtisReid/social_net_api/wiki/recommendation-object), callback(error, [learning_states_hash_table](https://github.com/KurtisReid/social_net_api/wiki/learning-state-hashtable)), [learning_states_hash_table](https://github.com/KurtisReid/social_net_api/wiki/learning-state-hashtable)) | calls get_new_state_transition and add_new_state
print_whole_table | none | iterates through hashtable and prints all elements.
get_new_state_transition | data, callback (err, key, state_transition_obj) | returns new state_transition
get_derived_knowledge_ID | data, callback (err, id, category) | returns derived_knowledge_ID
get_learning_state_ID | category, callback (err, lid) | returns pointer to the next learning state
get_output_knowledge_item_ID | category, callback (err, oid) | returns output_knowledge_item_ID
add_new_state | [learning state object](https://github.com/KurtisReid/social_net_api/wiki/learning-state-object), new_state_transition_key (string), current_state_key (string), [learning_states_hash_table](https://github.com/KurtisReid/social_net_api/wiki/learning-state-hashtable), callback | inserts new learning state into hashtable and makes last learning state point to it
get_current_state_key | callback(err, current_state_key) | gets the last used learning state key from a document

## Future
- [ ] store hashtable somewhere else