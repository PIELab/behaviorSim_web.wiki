These are the jquery custom event types used by the model builder:
### implemented ###
* "**selectNode**": a new node has been selected for focus.
* "selectNodeChange": selected node has been altered
    * "**selectNodeChange_lowP**": low priority (executed last)
    * "**selectNodeChange**": highest priority (executed first) (use this to trigger!!!)
* "**graphChange**": connectivity of the model has been altered
* "**modelComplete**": all nodes have just been specified (should only fire once)

### planned ###
* "**setHelpLevel**": sets the level of help to be shown