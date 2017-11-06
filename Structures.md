## Semantic Tags
Every piece of information in ASIP is stored with metadata. Semantic Tags are like words, which are used for describing metadata. There are 4 different types of Semantic Tags in the implementation: 

- [ ] [Normal Semantic Tags][1] are used for describing the Topic and the Type of information
- [ ] [Peer Semantic Tags][2] are used for describing the Peer dimension of information. They can represent either real persons, devices or machines. 	
- [ ] [Time Semantic Tags][3] are used for describing the period of time in which a piece of information is relevant. 
- [ ] [Spatial Semantic Tags][4] are used for describing the location in which a piece of information is relevant. 
- [ ] [Predicate Semantic Tags][5] are used for describing the relation between two Semantic Tags wihtin a Semantic Net. This relation is directive from a source Semantic Tag to a target Semantic Tag and has also a name.

Each Semantic Tag has one or multiple Subject Identifiers, a name and a unique ID. Sepcial Semantic Tags like the Peer Semantic Tag possess additional attributes like an address.


All known Semantic Tags of a peer are forming the [Vocabulary][6] of the Peer. 

## Semantic Nets
Semantic Tags are nearly always stored wihtin a [SemanticNet][7]. A Semantic Net is a container for Semantic Tags. This container can additionally include multiple [Predicate Semantic Tags][8] for describing the relation between the Semantic Tags. Each type of Semantic Tag has its own special type of Semantic Net. For example in a Peer Semantic Net, only Peer Semantic Tags can be stored in it. 

## Knowledge and Knowledge Base
The [Knowledge Base][9] is the most important class of SharkPython. It contains all known Tags, Semantic Nets and Predicates of the Peer and offers methods for inserting new Knowledge into the Knowledge Base and exposing an interest. The Knowledge Base has only one attribute, the [Knowledge][10]. 


Knowledge contains [Vocabulary][6], [InfoData][11] and
[InfoContent][12]. Currently Info Data and Info Content are simple data holders. 



[1]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/SemanticTag.py
[2]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/PeerSemanticTag.py
[3]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/TimeSemanticTag.py
[4]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/SpatialSemanticTag.py
[5]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/PredicateSemanticTag.py
[6]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/Vocabulary.py
[7]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/SemanticNet.py
[8]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/PredicateSemanticTag.py
[9]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/Knowledge Base.py
[10]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/Knowledge.py
[11]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/InfoData.py
[12]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/InfoContent.py