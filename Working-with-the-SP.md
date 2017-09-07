# Gathering metrics from the SONATA Service Platform

Working with metrics coming from the SONATA Service Platform is only a simple modification of the [Working with son-emu tutorial](Working-with-son-emu.md)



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