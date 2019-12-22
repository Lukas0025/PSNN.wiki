Model is base class in lib. It allows you to merge individual layers and place them in your network, and then work with the neural network as a whole.

**init code:**
```python
from PSNN import model

mymodel = model(array of layers objects)
```
**init exmaple:**
```python
from PSNN import model, layers, activation

netmodel = model([
  layers.dense(2, activation.sigmoid()),
  layers.dense(1, activation.sigmoid())
])
```