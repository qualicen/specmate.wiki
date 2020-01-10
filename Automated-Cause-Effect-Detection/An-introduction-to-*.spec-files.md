# TODO

*.spec files are used to to define rules and tags for the Natural-Language-Processing which can be used by Specmate to analyses requirements.

## Structure of a definition in Spec-Files
Every definition of a block in Spec-files follow the same pattern: 
``` 
def [Keyword(s)] [Name] {  
    
}
```

## Keywords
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
Subtrees are always surrounded by square brackets.  
### Chaining simple rules
Simple rules can be chained.  
`[A] - dep -> [B] - dep2 -> [C]`
### Using POS-Tags
Instead of subtrees also POS-Tags can be used.  
`[A] - dep -> AT - dep2 -> [C]`  
This rule matches sentences where subtree _A_ is connected to an article (POS-Tag: AT) by the dependency _dep_ and the article is connected with subtree _B_ by dependency _dep2_.
### Use multiple rules in one rule-definition
If a sentence should match multiple rules, every new rule can be written in a new line.  
```
[A] - dep -> [B]  
[A] - det -> AT  
```
This rules matches sentences where a subtree _A_ exists which is connected to _B_ **and** _A_ is connected with an article (POS-Tag: AT) by the dependency _det_ for determiner.  
### Using specific words
If a rule should match specific words, these can be used instead of subtrees or POS-Tags.  
`[A] - det -> 'the'`  
_A_ has the determiner _the_. Case-sensivity is not important.
### Specifying words with POS-Tags
If a word should have only one specific POS-Tag, this can be forced by the following:  
`AT:'the'`  
### Specifying words/POS-Tags with subtrees
Words/POS-tags can be specified as a subtree.  
`'the':[TMP]`  
The _the_ is the head of the _TMP_ subtree and is not considered in the final result, because it is the _TMP_ subtree.
### Multiple words as one element
If a sentence can match multiple words, a list of words can be added to the rule.  
`[A] - det -> ('the'|'a')`  
_A_ can have the determiner _the_ or _a_.
### Wildcard *
It is possible to use the wildcard operator `*`.  
`AT:*:[A]`  
This matches every word which is an article and set it as subtree _A_.


## Comments
Comments follows the Java convention. `/* [comment] */` for block-comments an `// [comment]` for inline-comments

## Example
The following example has the POS-Tags _AT_, _X_ and _Y_, the dependencies _dep_, _dep2_ and _det_, the subtrees _A_, _B_ and _TMP_ and the rule _pattern1_. The rule matches all sentences, which consists of a subtree _A_ which is connected  with subtree _B_ by depencency _dep_ and subtree _B_ has the article _the_ or _a_ as determiner. Additionally subtree _A_ has a subtree _TMP_ connected by dependency _dep2_ which should not exists in the final result.
```
def tagset parts-of-speech EN.POS {  
  /* Article */  
  AT  
  X  
  Y  
}  
  
def tagset dependencies EN.DEP {  
  dep  
  dep2  
  det  
}  
  
def subtrees A, B, TMP  

def rule pattern1 {  
  [A] - dep -> [B] - det -> AT:('the'|'a')  
  [A] - dep2 -> [TMP]  
}
```