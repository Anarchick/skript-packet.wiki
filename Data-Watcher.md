A Data Watcher contains a list of data in the form of an index (Integer) associated with a value (Object).

Data Watchers are utilized for manipulating the `play_server_entity_metadata` packet. For example, you can create a glowing effect on the client side.

You should refer to the [Entity Metadata Format](https://wiki.vg/Entity_metadata#Entity_Metadata_Format) to understand how to manipulate the Data Watcher.

Be cautious with the type of the value! It can be a Byte, Float, etc., so you must use the [ExprNumberAs](https://skripthub.net/docs/?id=6081) to convert the value to the correct type.


