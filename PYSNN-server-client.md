**note:** the server for PYSNN models has its own repository https://github.com/Lukas0025/PYSNN_models_server

# terminal app
The terminal app is part of pysnn 0.1.2 and higher. It helps you find, download, or upload models.

```
usage: pysnn [-h] [--server SERVER] [--model MODEL] [--download DOWNLOAD]
             [--of OF] [--upload UPLOAD] [--desc DESC] [--loss LOSS]
             [--name NAME] [--register] [--search SEARCH]

Terminal app for PYSNN

optional arguments:
  -h, --help           show this help message and exit
  --server SERVER      set custom PYSNN models server
                       (--server=http://example.com/api.php)
  --model MODEL        show info about model (--model=PYSNN/test)
  --download DOWNLOAD  download model (--download=PYSNN/test)
  --of OF              output file for some actions (--of=/test/test.nn)
  --upload UPLOAD      upload model to server (--upload=/test/test.nn)
  --desc DESC          description of model for upload (--desc=this model do
                       ....)
  --loss LOSS          loss of model what you want upload (--loss=0.001)
  --name NAME          name of model what you want upload (--name=hello)
  --register           register user on server
  --search SEARCH      search for model with name like this (--search=test)

```

# lib parts
part for server management is located in `PYSNN.server_tools`. Below are its features.
*` __init__(self, model)` - model is instance of model class
* `upload(self, user, password, model, name, description, loss)` - model is instance of model class
* `getModelInfo(self, name)` - get model info in json
* `register(self, name, password)` - register new user on server
* `findModel(self, name)` - search for model with name like param name

# methods in model class
*`get(modelID)` - get model from models server (modelID example `PYSNN/mnsit`)