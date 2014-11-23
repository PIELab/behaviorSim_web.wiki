These are the jquery custom event types used by the model builder:
### implemented ###
* "**selectNode**": a new node has been selected for focus.
* "selectNodeChange": selected node has been altered
    * "**selectNodeChange**": normal priority (ALWAYS use this to trigger!!!)
    * "**selectNodeChange_highP**": listeners executed before normal priority listeners
    * "**selectNodeChange_higherP**": executes more firster
    * "**selectNodeChange_highestP**": exectues most firsterest
* "graphChange": connectivity of the model has been altered
    * "**graphChange**": normal priority (ALWAYS trigger with this one)
        * e.g. run simulations & make charts
        * update texts
    * "**graphChange_highP**": these trigger before normal priority listeners
        * e.g. check for multi-node strongly connected components (loops)
    * "**graphChange_higherP**": these trigger before high listeners
        * e.g. update underlying model object, draw graph
* "**modelComplete**": all nodes have just been specified (should only fire once)

### planned ###
* "**setHelpLevel**": sets the level of help to be shown