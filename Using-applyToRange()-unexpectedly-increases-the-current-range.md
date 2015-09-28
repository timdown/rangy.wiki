Code:

```
HighlightView.prototype._wrapNodesInRange = function(range){
  var i       = 0;
  var baseID  = this.getDOMId();
  var applier = rangy.createClassApplier("some-class", {
    elementTagName:   "span",
    ignoreWhiteSpace:  true,
    elementAttributes: this.getElProps(),
    onElementCreate: function(el, applier){
      el.id = baseID + "-" + i++;
    }
  });

  applier.applyToRange(range);
};

```

The above code modifies the given range object. Even when I try creating a new rangy object, the original gets updated. I am probably doing something very wrong but I didn't find any reference to this issue in the docs.

Thanks.