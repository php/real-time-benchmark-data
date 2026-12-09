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
| Time          |2026-12-09 00:47:47 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/48199147277 ([Artifacts](https://github.com/php/php-src/actions/runs/48199147277/artifacts/16237538701))|
| Changeset  |https://github.com/php/php-src/compare/aa889ab3c4..8a31a1389a|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39735|0.39970|0.00072|0.18%|0.39819|0.00%|0.39786|0.00%|1.049|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/aa889ab3c4)|0.38160|0.38259|0.00025|0.07%|0.38203|-4.06%|0.38198|-3.99%|0.572|8.614|0.000|25.89 MB|
|[PHP - master](https://github.com/php/php-src/commit/8a31a1389a)|0.38171|0.38302|0.00025|0.06%|0.38215|-4.03%|0.38214|-3.95%|0.754|8.614|0.000|25.89 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8a31a1389a)|0.35196|0.35419|0.00041|0.12%|0.35254|-11.46%|0.35250|-11.40%|1.906|8.614|0.000|26.38 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67647|0.67919|0.00049|0.07%|0.67697|0.00%|0.67683|0.00%|2.346|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/aa889ab3c4)|0.68405|0.68633|0.00047|0.07%|0.68486|1.17%|0.68484|1.18%|0.722|-8.614|0.000|26.43 MB|
|[PHP - master](https://github.com/php/php-src/commit/8a31a1389a)|0.67967|0.68118|0.00032|0.05%|0.68011|0.46%|0.68008|0.48%|1.581|-8.614|0.000|26.42 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8a31a1389a)|0.64486|0.64662|0.00033|0.05%|0.64537|-4.67%|0.64535|-4.65%|1.419|8.614|0.000|26.41 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59105|0.59556|0.00085|0.14%|0.59260|0.00%|0.59246|0.00%|1.168|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/aa889ab3c4)|0.59050|0.59298|0.00051|0.09%|0.59126|-0.23%|0.59118|-0.22%|1.674|7.483|0.000|26.37 MB|
|[PHP - master](https://github.com/php/php-src/commit/8a31a1389a)|0.59004|0.59343|0.00082|0.14%|0.59097|-0.28%|0.59070|-0.30%|1.988|7.180|0.000|26.35 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8a31a1389a)|0.51758|0.52078|0.00062|0.12%|0.51862|-12.48%|0.51846|-12.49%|1.674|8.614|0.000|26.28 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44365|0.45092|0.00109|0.24%|0.44489|0.00%|0.44481|0.00%|3.541|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/aa889ab3c4)|0.44926|0.45205|0.00071|0.16%|0.45037|1.23%|0.45027|1.23%|0.472|-8.359|0.000|26.37 MB|
|[PHP - master](https://github.com/php/php-src/commit/8a31a1389a)|0.44818|0.45425|0.00096|0.21%|0.45002|1.15%|0.44979|1.12%|1.706|-8.310|0.000|26.35 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8a31a1389a)|0.14806|0.16702|0.00264|1.77%|0.14897|-66.52%|0.14856|-66.60%|6.799|8.614|0.000|26.28 MB|
