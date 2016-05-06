
### Propositional Logic Proof Generator

A, at best, poor attempt to generate a proof tree using some simple logical equivalences.
The script outputs some HTML which you can paste into some website like [jsfiddle](https://jsfiddle.net/) to generate some boxes positioned in a way somewhat resembling a binary tree.
So if youre looking at the main function at the bottom of the script wanted to prove: 

¬ (P ↔ Q) = P ↔  ¬ Q

then you would need to add the premises to the root node: 


        formulasTest.add("~(P<Q)");
        formulasTest.add("~(P<~Q)");


### General idea:



    f(node){

        if there is a contradiction in list of formulas
            return true

        //do stuff...

        if (f(node1) AND f(node2))
            return true

      }