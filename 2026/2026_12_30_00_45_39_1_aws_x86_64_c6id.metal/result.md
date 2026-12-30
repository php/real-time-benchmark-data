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
| Time          |2026-12-30 00:45:39 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/52648519651 ([Artifacts](https://github.com/php/php-src/actions/runs/52648519651/artifacts/18201325809))|
| Changeset  |https://github.com/php/php-src/compare/fd39caf3c7..47d993f1b9|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39759|0.39975|0.00066|0.17%|0.39822|0.00%|0.39795|0.00%|1.224|0.000|1.000|26.73 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/fd39caf3c7)|0.38238|0.38421|0.00030|0.08%|0.38289|-3.85%|0.38286|-3.79%|1.704|8.614|0.000|26.23 MB|
|[PHP - master](https://github.com/php/php-src/commit/47d993f1b9)|0.38191|0.38316|0.00027|0.07%|0.38243|-3.96%|0.38238|-3.91%|0.648|8.614|0.000|25.91 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/47d993f1b9)|0.35316|0.35611|0.00078|0.22%|0.35445|-10.99%|0.35443|-10.94%|0.244|8.614|0.000|25.95 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67716|0.70358|0.00491|0.72%|0.67896|0.00%|0.67761|0.00%|3.994|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/fd39caf3c7)|0.67672|0.68347|0.00143|0.21%|0.67800|-0.14%|0.67742|-0.03%|2.287|1.493|0.136|26.28 MB|
|[PHP - master](https://github.com/php/php-src/commit/47d993f1b9)|0.67956|0.68117|0.00038|0.06%|0.68016|0.18%|0.68012|0.37%|0.744|-7.207|0.000|26.01 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/47d993f1b9)|0.65109|0.65578|0.00069|0.11%|0.65184|-3.99%|0.65169|-3.82%|4.082|8.614|0.000|26.18 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59067|0.59339|0.00067|0.11%|0.59215|0.00%|0.59209|0.00%|0.069|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/fd39caf3c7)|0.58957|0.59517|0.00095|0.16%|0.59047|-0.28%|0.59014|-0.33%|2.698|7.618|0.000|26.34 MB|
|[PHP - master](https://github.com/php/php-src/commit/47d993f1b9)|0.58810|0.59078|0.00053|0.09%|0.58908|-0.52%|0.58896|-0.53%|0.908|8.607|0.000|26.57 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/47d993f1b9)|0.51887|0.52054|0.00037|0.07%|0.51944|-12.28%|0.51941|-12.27%|0.863|8.614|0.000|26.24 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44340|0.44798|0.00079|0.18%|0.44478|0.00%|0.44470|0.00%|1.448|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/fd39caf3c7)|0.44734|0.45025|0.00071|0.16%|0.44873|0.89%|0.44867|0.89%|0.226|-8.559|0.000|26.34 MB|
|[PHP - master](https://github.com/php/php-src/commit/47d993f1b9)|0.44769|0.45068|0.00071|0.16%|0.44907|0.96%|0.44903|0.97%|0.197|-8.593|0.000|26.57 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/47d993f1b9)|0.14313|0.14536|0.00055|0.38%|0.14380|-67.67%|0.14363|-67.70%|1.481|8.614|0.000|26.24 MB|
