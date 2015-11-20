最新文档已经移至：http://bladejava.com/


```sh
siege -c 100 -r 100 -b http://139.196.5.229:9000/index
```

```sh
Transactions:		       10000 hits		//完成10000次处理
Availability:		      100.00 %			//100.00 % 成功率
Elapsed time:		       10.56 secs 		//总共使用时间
Data transferred:	        0.11 MB 		//共数据传输 0.11 MB
Response time:		        0.10 secs 		//响应时间，显示网络连接的速度
Transaction rate:	      946.97 trans/sec 	//平均每秒完成 946.97 次处理
Throughput:		        0.01 MB/sec 		//平均每秒传送数据
Concurrency:		       94.66 			//实际最高并发连接数
Successful transactions:       10000 		//成功处理次数
Failed transactions:	           0 		//失败处理次数
Longest transaction:	        2.17 		//每次传输所花最长时间
Shortest transaction:	        0.00 		//每次传输所花最短时间
```