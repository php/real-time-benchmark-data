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
| Time          |2026-12-01 01:06:03 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/46550527900 ([Artifacts](https://github.com/php/php-src/actions/runs/46550527900/artifacts/15443061928))|
| Changeset  |https://github.com/php/php-src/compare/37705cd8ef..6e2ef1b329|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39376|0.39599|0.00071|0.18%|0.39443|0.00%|0.39414|0.00%|1.334|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/37705cd8ef)|0.37652|0.37988|0.00055|0.15%|0.37724|-4.36%|0.37714|-4.31%|3.557|8.614|0.000|25.91 MB|
|[PHP - master](https://github.com/php/php-src/commit/6e2ef1b329)|0.37728|0.38021|0.00046|0.12%|0.37795|-4.18%|0.37786|-4.13%|2.758|8.614|0.000|25.91 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6e2ef1b329)|0.34618|0.34739|0.00023|0.07%|0.34686|-12.06%|0.34687|-11.99%|-0.193|8.614|0.000|26.43 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67098|0.68487|0.00212|0.32%|0.67205|0.00%|0.67155|0.00%|5.167|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/37705cd8ef)|0.67326|0.68093|0.00163|0.24%|0.67432|0.34%|0.67364|0.31%|2.642|-7.931|0.000|26.41 MB|
|[PHP - master](https://github.com/php/php-src/commit/6e2ef1b329)|0.67242|0.67466|0.00046|0.07%|0.67294|0.13%|0.67284|0.19%|2.161|-7.276|0.000|26.40 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6e2ef1b329)|0.64050|0.64613|0.00094|0.15%|0.64132|-4.57%|0.64105|-4.54%|3.537|8.614|0.000|26.39 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58693|0.59232|0.00105|0.18%|0.58874|0.00%|0.58867|0.00%|0.838|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/37705cd8ef)|0.58553|0.58825|0.00070|0.12%|0.58636|-0.40%|0.58619|-0.42%|1.474|8.076|0.000|26.40 MB|
|[PHP - master](https://github.com/php/php-src/commit/6e2ef1b329)|0.58548|0.58830|0.00070|0.12%|0.58631|-0.41%|0.58615|-0.43%|1.660|8.111|0.000|26.40 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6e2ef1b329)|0.51249|0.51695|0.00083|0.16%|0.51339|-12.80%|0.51322|-12.82%|2.722|8.614|0.000|26.26 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44343|0.44590|0.00057|0.13%|0.44453|0.00%|0.44448|0.00%|0.266|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/37705cd8ef)|0.45525|0.45773|0.00053|0.12%|0.45685|2.77%|0.45685|2.78%|-0.443|-8.614|0.000|26.40 MB|
|[PHP - master](https://github.com/php/php-src/commit/6e2ef1b329)|0.45674|0.45904|0.00062|0.14%|0.45784|2.99%|0.45767|2.97%|0.308|-8.614|0.000|26.40 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6e2ef1b329)|0.14737|0.15158|0.00057|0.39%|0.14779|-66.75%|0.14772|-66.77%|6.248|8.614|0.000|26.26 MB|
