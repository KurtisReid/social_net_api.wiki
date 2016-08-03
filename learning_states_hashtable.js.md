## General
Methods that modify the learning states hashtable


Working   | Partially |
--------- | ------

## Functions 
Function name | elements | function | working
------------- | -------- | -------- | -------
make_new_hash_table | callback(error, ls_hash_table) | constructor for new hashtable | yes
set_learning_states_hash_table | (key, [learning state object](https://github.com/KurtisReid/social_net_api/wiki/learning-state-object)) | adds passed value to hashtable based on passed key | no <sub>[see issue](https://github.com/KurtisReid/social_net_api/issues/2)</sub>
read_from_file | callback(error) | reads data from file, inserts it into hashtable | No
write_to_file | [learning state hashtable](https://github.com/KurtisReid/social_net_api/wiki/learning-state-hashtable) | takes passed hashtable, truns it into a javascript object prints it to a file | partially
add_to_hash | (key, data, callback(null, [learning state hashtable](https://github.com/KurtisReid/social_net_api/wiki/learning-state-hashtable))) | puts data into hashtable | No<sub>[see issue](https://github.com/KurtisReid/social_net_api/issues/2)</sub>


## Issues
- [ ] [learning_states_hash_table.put(key, data); drops whole program](https://github.com/KurtisReid/social_net_api/issues/2)

## Future
- [ ] store info into a hash table
- [ ] insert into LFST