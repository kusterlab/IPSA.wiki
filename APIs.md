# Predicted spectra

```
curl -X GET   https://www.proteomicsdb.org/logic/api/getFragmentationPrediction.xsjs  -d '{"sequence":["TDLHAFENLEIIR","TDLHAFENLEIIR"],"charge" : [2, 3],"ce" : [25, 30]}'
```
### R

```{r, cache=TRUE}
require(httr)
require(jsonlite)


data = '{"sequence": ["TDLHAFENLEIIR", "TDLHAFENLEIIR"], "charge": [2, 3], "ce": [25, 30]}'

res <- httr::POST(url = 'https://www.proteomicsdb.org/logic/api/getFragmentationPrediction.xsjs',  body = data)
content(res)[[1]]
```

### PYTHON


```
import requests

data = '{\n\t"sequence" : ["TDLHAFENLEIIR", "TDLHAFENLEIIR"],\n\t"charge" : [2, 3],\n\t"ce" : [25, 30]\n}'
response = requests.get('https://www.proteomicsdb.org/logic/api/getFragmentationPrediction.xsjs', data=data)
print(response.text)      
```

# Experimental spectra
```
https://www.proteomicsdb.org/logic/api/getReferenceSpectrum.xsjs?sequence=SCTLFPQNPNLPPPSTRER&mods=Carbamidomethyl@C2&charge=3
```