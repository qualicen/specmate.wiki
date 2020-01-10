# TODO

*.spec files are used to to define rules and tags for the Natural-Language-Processing which can be used by Specmate to analyses requirements.

# Structure of a definition in Spec-Files
Every definition of a block in Spec-files follow the same pattern:  
`def [Keyword(s)] [Name] {`  
`     [Content]`  
`}`

# Keywords
### def
`def` starts the definition of a new rule, tagset, etc.
**Every** block starts with `def`.

### tagset parts-of-speech
Defines tags for the POS of every word. Example: _JJ_ for adjectives

### tagset dependencies
Defines the tags for the dependencies between the words. Example _det_ between _the_ and _tree_ for determiner

### subtrees
Defines the subtrees which are allowed to use in the rules. This command needs no curved brackets. Example: 
`def subtree Cause, Effect, Sub_A`  
defines the three subtrees Cause, Effect and Sub_A which can be used in the rules to define the roles of the part of sentence.  
The subtree TMP and every subtree starting with TMP* is deleted from the final result.

### rule 
Defines a rule for the NLP processing. 

# Syntax of a rule
The Specmate-NLP creates the models if the sentences matches the patterns defined in the rules. 
### Simple rules
A simple rule looks like the following:  
`[A] - dep -> [B]`  
This rule would match every sentence, where a subtree _A_ is connected with a subtree _B_ by the dependency _dep_.
Subtrees are always sourrounded by square brackets.  
### Chaining simple rules
Simple rules can be chained.  
`[A] - dep -> [B] - dep2 -> [C]`
### Using POS-Tags
Instead of subtrees also POS-Tags can be used.  
`[A] - dep -> AT - dep2 -> [C]`  
This rule matches sentences where subtree _A_ is connected to an article (POS-Tag: AT) by the dependency _dep_and the article is connected with subtree _B_ by dependency _dep2_.
### Use multiple rules for one rule-definition
If a sentence should match multiple rules, every new rule can be written in a new line.
`[A] - dep -> [B]`  
`[B] - det -> AT`  
This rules matches sentences where a subtree _A_ exists with is connected to _B_ **and** _B_ is connected with an article (POS-Tag: AT) by the dependency _det_ for determiner.  

# Comments
Comments follows the Java convention. `/* [comment] */` for block-comments an `// [comment]` for inline-comments