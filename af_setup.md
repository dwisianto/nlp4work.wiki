

- configuration
  - load example dags
  - refresing dags
    - https://stackoverflow.com/questions/43606311/refreshing-dags-without-web-server-restart-apache-airflow
    - # Number of seconds after which a DAG file is parsed. The DAG file is parsed every
    - # ``min_file_process_interval`` number of seconds. Updates to DAGs are reflected after
    - # this interval. Keeping this number low will increase CPU usage.
    - min_file_process_interval = 30
