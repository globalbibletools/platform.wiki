```mermaid
architecture-beta
  service db(database)[Postgres Database]
  service audiobucket(database)[Audio Bucket]
  service server(server)[Nextjs Server]
  service import_lambda(server)[Import Lambda]
  service export_lambda(server)[Export Lambda]
  service import_queue(server)[Import SQS]
  service export_queue(server)[Export SQS]
  service scheduler(server)[Event Bridge Scheduler]
  service mailer(server)[SES]

  junction junctionData1
  junctionData1:T -- B:server
  junctionData1:L -- R:audiobucket
  junctionData1:R -- L:db

  junction junctionData2
  junctionData2:T -- B:import_lambda
  junctionData2:L -- R:db
  junctionData2:B -- T:export_lambda

  import_queue:R -- L:import_lambda
  export_queue:R -- L:export_lambda

  server:R -- L:import_queue
  scheduler:R -- L:export_queue

  mailer:R -- L:server
```