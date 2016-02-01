MySQL:
ORCAS 1.8M samples  Completed 200 OK in 6790ms (Views: 731.4ms | ActiveRecord: 6045.4ms)
portal  .68M samples  Completed 200 OK in 2755ms (Views: 779.6ms | ActiveRecord: 1944.4ms)
3d 2.2M Completed 200 OK in 24758ms (Views: 950.3ms | ActiveRecord: 23757.5ms)

After dashboard_helper refactor:
ORCAS 1.8M samples   Completed 200 OK in 3895ms (Views: 785.3ms | ActiveRecord: 3044.5ms)
portal  .68M samples   200 OK in 1971ms (Views: 740.3ms | ActiveRecord: 1143.0ms)
3d 2.2M Completed 200 OK in 6995ms (Views: 1117.7ms | ActiveRecord: 5761.7ms)

Postgres:
MBP     1.6M samples  Completed 200 OK in 6681ms (Views: 1406.5ms | ActiveRecord: 5214.6ms)
Change shared_buffers to 1024MB:
Completed 200 OK in 5335ms (Views: 723.3ms | ActiveRecord: 4532.8ms)

Changed work_mem to 1024B:
Completed 200 OK in 5849ms (Views: 1085.6ms | ActiveRecord: 4645.9ms)

Enabled all of the query tuning options:
Completed 200 OK in 5551ms (Views: 1117.3ms | ActiveRecord: 4313.1ms)

Refactor dashboard query so that counts for all instruments are created in one query
Completed 200 OK in 4337ms (Views: 1032.0ms | ActiveRecord: 3241.5ms)

MySQL:
Refactor dashboard query so that counts for all instruments are created in one query
MBP .54M samples  Completed 200 OK in 2853ms (Views: 788.4ms | ActiveRecord: 2017.6ms)
MBP .72M samples  Completed 200 OK in 3487ms (Views: 753.1ms | ActiveRecord: 2681.7ms)
