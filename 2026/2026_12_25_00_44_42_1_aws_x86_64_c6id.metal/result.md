### AWS x86_64 (c6id.metal)

|  Attribute    |     Value      |
|---------------|----------------|
| Environment   |aws|
| Instance type |c6id.metal|
| Architecture  |x86_64|
| CPU           |Intel(R) Xeon(R) Platinum 8375C CPU @ 2.90GHz, 64 cores @ 2900 MHz|
| CPU settings  |disabled deeper C-states, disabled turbo boost, disabled hyper-threading|
| RAM           |251 GB|
| Kernel        |6.18.56-125.164.amzn2023.x86_64|
| OS            |Amazon Linux 2023.12.20261026|
| GCC           |14.2.1|
| Binary layout strategy |none|
| Time          |2026-12-25 00:44:42 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/51696152050 ([Artifacts](https://github.com/php/php-src/actions/runs/51696152050/artifacts/17815515234))|
| Changeset  |https://github.com/php/php-src/compare/8cbf807a29..4a61f3a85b|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39417|0.39660|0.00085|0.21%|0.39513|0.00%|0.39459|0.00%|0.390|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8cbf807a29)|0.37895|0.38036|0.00030|0.08%|0.37953|-3.95%|0.37953|-3.82%|0.511|8.614|0.000|26.23 MB|
|[PHP - master](https://github.com/php/php-src/commit/4a61f3a85b)|0.37889|0.37993|0.00021|0.06%|0.37937|-3.99%|0.37935|-3.86%|0.355|8.614|0.000|26.24 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4a61f3a85b)|0.35174|0.35346|0.00042|0.12%|0.35243|-10.81%|0.35236|-10.70%|0.469|8.614|0.000|26.31 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67299|0.67819|0.00101|0.15%|0.67383|0.00%|0.67349|0.00%|2.650|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8cbf807a29)|0.67600|0.67822|0.00043|0.06%|0.67653|0.40%|0.67642|0.43%|2.044|-7.862|0.000|26.39 MB|
|[PHP - master](https://github.com/php/php-src/commit/4a61f3a85b)|0.67392|0.67742|0.00054|0.08%|0.67468|0.13%|0.67459|0.16%|3.045|-6.053|0.000|26.39 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4a61f3a85b)|0.64392|0.64772|0.00059|0.09%|0.64464|-4.33%|0.64451|-4.30%|3.075|8.614|0.000|26.33 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58785|0.59226|0.00092|0.16%|0.58941|0.00%|0.58922|0.00%|0.711|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8cbf807a29)|0.58598|0.58860|0.00054|0.09%|0.58691|-0.42%|0.58677|-0.42%|1.731|8.435|0.000|26.29 MB|
|[PHP - master](https://github.com/php/php-src/commit/4a61f3a85b)|0.58615|0.58927|0.00066|0.11%|0.58694|-0.42%|0.58682|-0.41%|1.811|8.221|0.000|26.36 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4a61f3a85b)|0.51507|0.51766|0.00066|0.13%|0.51589|-12.47%|0.51569|-12.48%|1.397|8.614|0.000|26.37 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44364|0.45148|0.00136|0.30%|0.44500|0.00%|0.44469|0.00%|3.172|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8cbf807a29)|0.44756|0.45172|0.00076|0.17%|0.44860|0.81%|0.44843|0.84%|1.535|-7.952|0.000|26.29 MB|
|[PHP - master](https://github.com/php/php-src/commit/4a61f3a85b)|0.44729|0.45010|0.00064|0.14%|0.44860|0.81%|0.44866|0.89%|0.105|-7.945|0.000|26.36 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4a61f3a85b)|0.14265|0.14372|0.00027|0.19%|0.14321|-67.82%|0.14318|-67.80%|-0.111|8.614|0.000|26.37 MB|
