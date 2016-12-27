## 集群配置信息

| 配置项                            | 默认值        | 作用                                       |
| ------------------------------ | ---------- | ---------------------------------------- |
| `cluster_members`              | `""`       | 逗号分隔的集群成员，如example.com:8000,example.com:9000 |
| `server_id`                    | `1`        | 当前节点在集群成员中的偏移量                           |
| `ins_data_dir`                 | `"data"`   | 数据存放路径                                   |
| `ins_binlog_dir`               | `"binlog"` | 同步的log存放路径                               |
| `max_cluster_size`             | `10`       | nexus集群最大节点数量                            |
| `log_rep_batch_max`            | `500`      | 批量日志同步时单次同步最大值                           |
| `replication_retry_timespan`   | `2000`     | 日志同步失败后重试等待时间                            |
| `elect_timeout_min`            | `150`      | 选举超时时间的最小值，单位ms                          |
| `elect_timeout_max`            | `300`      | 选举超时时间的最大值，单位ms                          |
| `session_expire_timeout`       | `6000000`  | 客户端session超时时间，单位us                      |
| `max_write_pending`            | `10000`    | 写操作队列最大长度，超出会拒绝写请求                       |
| `max_commit_pending`           | `10000`    | commit队列最大长度，超出会拒绝日志同步                   |
| `ins_data_compress`            | `true`     | 数据写入leveldb时是否压缩                         |
| `ins_binlog_compress`          | `true`     | 同步的log写入leveldb时是否压缩                     |
| `ins_gc_interval`              | `60`       | 垃圾清零时间间隔，单位s                             |
| `ins_max_throughput_in`        | `-1`       | nexus集群最大入带宽限制，单位MB/s，-1表示无限制            |
| `ins_max_throughput_out`       | `-1`       | nexus集群最大出带宽限制，单位MB/s，-1表示无限制            |
| `ins_data_block_size`          | `4`        | 数据存储leveldb块大小，单位MB                      |
| `ins_binlog_block_size`        | `4`        | 同步的log存储leveldb块大小，单位MB                  |
| `ins_data_write_buffer_size`   | `4`        | 数据存储leveldb写缓冲区大小，单位MB                   |
| `ins_binlog_write_buffer_size` | `4`        | 同步的log存储leveldb写缓冲区大小，单位MB               |
| `performance_interval`         | `1000`     | rpc数据统计单位时间，单位ms                         |
| `performance_buffer_size`      | `60`       | rpc数据统计缓冲区大小                             |
| `ins_trace_ratio`              | `0.001`    | rpc调用时输出调用者地址到日志到概率                      |
| `ins_log_file`                 | `stdout`   | 日志文件位置，如为stdout则输出到标准输出                  |
| `ins_log_size`                 | `1024`     | 日志文件单个文件大小限制，单位MB                        |
| `ins_log_total_size`           | `10240`    | 日志文件总大小限制，单位MB                           |

nexus使用GFlags来解析命令行参数，参数可通过命令行传入，也可以逐行写入flag文件，然后用`flagfile`选项来指导flag文件。

```shell
$ cat ins.flag
--cluster_members=example.com:4000,example.com:5000,example:6000
--log_rep_batch_max=10
$ ./ins --flagfile=ins.flag --server_id=1
...
```

## 客户端配置信息

为方便使用，nexus客户端可以直接使用集群的flag文件，但无关参数会被忽略。接入sdk的可以调用sdk提供的`ParseFlagFromArgs`接口来解析这些选项，针对客户端的选项会被忽略。

| 配置项                        | 默认值       | 作用                                       |
| -------------------------- | --------- | ---------------------------------------- |
| `cluster_members`          | `""`      | 逗号分隔的集群成员，如example.com:8000,example.com:9000 |
| `ins_log_file`             | `stdout`  | 日志文件位置，如为stdout则输出到标准输出                  |
| `ins_log_size`             | `1024`    | 日志文件单个文件大小限制，单位MB                        |
| `ins_log_total_size`       | `10240`   | 日志文件总大小限制，单位MB                           |
| `ins_watch_timeout`        | `120`     | watch操作单次rpc超时时间，单位s                     |
| `ins_backup_watch_timeout` | `115`     | 备份watch操作单词rpc超时时间，单位s                   |
| `ins_sdk_session_timeout`  | `6000000` | sdk与集群的session超时时间，不应大于`session_expire_timeout`，计划废除该选项，单位us |
| `ins_cmd`                  | `""`      | 客户端专用，指定客户端的操作                           |
| `ins_key`                  | `"key"`   | 客户端专用，指定key用于get/lock/unlock/login/logout等操作 |
| `ins_value`                | `"v123"`  | 客户端专用，指定value用于get/lock/unlock/login/logout等操作 |
| `ins_start_key`            | `""`      | 客户端专用，指定start key用于scan操作                |
| `ins_end_key`              | `""`      | 客户端专用，指定end key用于scan操作                  |
| `ins_rm_binlog_server_id`  | `""`      | 客户端专用，指定server id用于清理同步的log              |
| `ins_rm_binlog_index`      | `0`       | 客户端专用，清理指定index前的所有同步的log                |

客户端可以通过sandbox中的包装脚本来访问，这样就可以避免使用这些繁琐的参数。但仍然要指定sdk需要的`cluster_members`等配置项，可以将集群的flag文件放到sandbox文件夹中代替。