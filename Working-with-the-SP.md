# Gathering metrics from the SONATA Service Platform

Working with metrics coming from the SONATA Service Platform is only a simple modification of the [Working with son-emu tutorial](Working-with-son-emu)

The low-level code section that fetch metrics needs to be adapted:

```python
from son_analyze.ops import batch

query = 'container_memory_usage_bytes{name="mn.empty_vnf1"}'
end = arrow.utcnow()
start = end.replace(minutes=-15)
step = datetime.timedelta(seconds=1)
req = batch.batch_raw_query('http://sp.int3.sonata-nfv.eu:32001/api/v2', start, end, step, query)

_x = PrometheusData(json.dumps(req.json()))
all_dataframes = build_sonata_df_by_id(_x)
```

In this code snippet:
* `query` describe the targeted metric on a specific VNF
* `end` and `start` are time stamps for delimiting the batch we want to retrieve
* `step` is the time frequency for the metric batch
* The call to `batch.batch_raw_query` contacts the SONATA service platform and fetchs the metrics
After the data is transformed into a dataframe (`all_dataframes`), the following steps explained in the [Working with son-emu tutorial](https://nbviewer.jupyter.org/github/sonata-nfv/son-analyze/blob/master/son-scikit/src/son_scikit/resources/tutorials/Basic_quering_emulator.ipynb#Basic-plotting-with-metrics-from-son-emu) are the same.