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
| Time          |2026-12-18 00:43:26 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/50194832816 ([Artifacts](https://github.com/php/php-src/actions/runs/50194832816/artifacts/17184490655))|
| Changeset  |https://github.com/php/php-src/compare/532f1cf330..2a09c74e25|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39736|0.39954|0.00071|0.18%|0.39808|0.00%|0.39774|0.00%|1.084|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/532f1cf330)|0.38254|0.38343|0.00022|0.06%|0.38301|-3.79%|0.38298|-3.71%|-0.165|8.614|0.000|25.88 MB|
|[PHP - master](https://github.com/php/php-src/commit/2a09c74e25)|0.38389|0.38528|0.00028|0.07%|0.38444|-3.43%|0.38445|-3.34%|0.383|8.614|0.000|26.25 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/2a09c74e25)|0.35473|0.35714|0.00060|0.17%|0.35567|-10.65%|0.35543|-10.64%|0.666|8.614|0.000|26.32 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67627|0.69884|0.00391|0.58%|0.67802|0.00%|0.67682|0.00%|4.384|0.000|1.000|26.88 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/532f1cf330)|0.67935|0.68381|0.00081|0.12%|0.68025|0.33%|0.67997|0.46%|2.524|-7.145|0.000|26.43 MB|
|[PHP - master](https://github.com/php/php-src/commit/2a09c74e25)|0.67760|0.68079|0.00061|0.09%|0.67833|0.05%|0.67817|0.20%|2.287|-5.994|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/2a09c74e25)|0.64894|0.65304|0.00067|0.10%|0.64958|-4.19%|0.64946|-4.04%|3.780|8.614|0.000|26.35 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59070|0.59387|0.00075|0.13%|0.59203|0.00%|0.59193|0.00%|0.505|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/532f1cf330)|0.58990|0.59266|0.00064|0.11%|0.59056|-0.25%|0.59037|-0.26%|2.214|7.421|0.000|26.41 MB|
|[PHP - master](https://github.com/php/php-src/commit/2a09c74e25)|0.58880|0.59231|0.00075|0.13%|0.58967|-0.40%|0.58950|-0.41%|2.114|7.966|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/2a09c74e25)|0.51798|0.52111|0.00070|0.14%|0.51873|-12.38%|0.51858|-12.39%|1.932|8.614|0.000|26.39 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44362|0.44626|0.00058|0.13%|0.44455|0.00%|0.44452|0.00%|0.849|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/532f1cf330)|0.44790|0.45093|0.00080|0.18%|0.44919|1.05%|0.44919|1.05%|0.204|-8.614|0.000|26.41 MB|
|[PHP - master](https://github.com/php/php-src/commit/2a09c74e25)|0.44753|0.45038|0.00059|0.13%|0.44898|1.00%|0.44911|1.03%|-0.119|-8.614|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/2a09c74e25)|0.14389|0.14571|0.00033|0.23%|0.14432|-67.54%|0.14429|-67.54%|2.306|8.614|0.000|26.39 MB|
