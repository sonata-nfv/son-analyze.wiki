# Son-analyze architecture

`Son-analyze` is a command line tool for service developer to analyse their services' metrics.

It is coded in Python and relies on Jupyter for the visualisation and pandas, scikit for the analysing framework.

The following figure displays the current `son-analyze`'s architecture:

[[images/Architecture_01.png]]

First, the right part of the image shows that:
* Network services are running inside the SONATA emulator or Service Platform
* Various probes gather metrics on their VNFs. These metrics are stored inside a Prometheus database

Then, the left part is about the service developer running `son-analyze` on his development machine:
* The service developer first starts an analysing session using `son-analyze`
* `son-analyze` instantiates a Docker container which contains the environment
  * This environment fronted is a Jupyter server. In it, the service developer can create notebooks for each analysis.
  * To accomplish them, various libraries are pre-installed inside the `son-analyze` environment, such as:
    * Pandas: to work with dataframes
    * Scikit, or PyFlux to find correlations, anomalies of the data
  * The `son-analyze` environment also contains custom libraries to work with SONATA services:
    * With them, the environment can query metrics data from the SONATA emulator or Service Platform
    * The metrics are gathered in a bacth fashion, supporting any time range or time step
    * The metrics are automatically structured in Dataframe

