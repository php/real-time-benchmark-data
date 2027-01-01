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
| Time          |2027-01-01 00:49:38 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/53064728637 ([Artifacts](https://github.com/php/php-src/actions/runs/53064728637/artifacts/18373205781))|
| Changeset  |https://github.com/php/php-src/compare/8883eab4a3..38a986fb50|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39349|0.39566|0.00072|0.18%|0.39418|0.00%|0.39383|0.00%|1.205|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8883eab4a3)|0.37973|0.38211|0.00035|0.09%|0.38022|-3.54%|0.38014|-3.47%|3.310|8.614|0.000|26.26 MB|
|[PHP - master](https://github.com/php/php-src/commit/38a986fb50)|0.37964|0.38088|0.00026|0.07%|0.38028|-3.53%|0.38032|-3.43%|-0.526|8.614|0.000|26.26 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/38a986fb50)|0.34879|0.35042|0.00039|0.11%|0.34925|-11.40%|0.34913|-11.35%|1.409|8.614|0.000|26.30 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67129|0.67896|0.00175|0.26%|0.67240|0.00%|0.67180|0.00%|3.033|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8883eab4a3)|0.67844|0.68055|0.00046|0.07%|0.67900|0.98%|0.67891|1.06%|1.357|-8.269|0.000|26.35 MB|
|[PHP - master](https://github.com/php/php-src/commit/38a986fb50)|0.67636|0.68246|0.00103|0.15%|0.67703|0.69%|0.67678|0.74%|3.963|-7.414|0.000|26.22 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/38a986fb50)|0.64406|0.64695|0.00046|0.07%|0.64491|-4.09%|0.64484|-4.01%|1.716|8.614|0.000|26.32 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58712|0.59116|0.00102|0.17%|0.58850|0.00%|0.58816|0.00%|0.860|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8883eab4a3)|0.58934|0.59255|0.00071|0.12%|0.59041|0.33%|0.59020|0.35%|1.274|-7.338|0.000|26.26 MB|
|[PHP - master](https://github.com/php/php-src/commit/38a986fb50)|0.58899|0.59240|0.00086|0.14%|0.58997|0.25%|0.58964|0.25%|1.136|-6.167|0.000|26.27 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/38a986fb50)|0.51594|0.51921|0.00072|0.14%|0.51674|-12.19%|0.51656|-12.17%|2.129|8.614|0.000|26.31 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44302|0.44725|0.00077|0.17%|0.44459|0.00%|0.44452|0.00%|0.790|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8883eab4a3)|0.44784|0.45058|0.00071|0.16%|0.44907|1.01%|0.44909|1.03%|0.150|-8.614|0.000|26.28 MB|
|[PHP - master](https://github.com/php/php-src/commit/38a986fb50)|0.44773|0.45059|0.00068|0.15%|0.44910|1.01%|0.44921|1.06%|-0.061|-8.614|0.000|26.28 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/38a986fb50)|0.14304|0.14670|0.00062|0.43%|0.14377|-67.66%|0.14358|-67.70%|2.461|8.614|0.000|26.33 MB|
