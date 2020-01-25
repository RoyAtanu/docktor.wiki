Docktor is a data scrapper utility and a few open source tools are needed to work with it -

1. Of course, Docker - API endpoint should be enabled in Docker for enabling Docktor to pull data
2. InfluxDB - Docker saves the time-series data into an InfluxDB instance
3. Grafana - Docktor doesn't include an UI. So, the visualize the data, Grafana is needed

** You should be able to use any visualization tool that supports InfluxDB, though **
