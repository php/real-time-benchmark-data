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
| Time          |2026-12-24 00:45:45 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/51475720448 ([Artifacts](https://github.com/php/php-src/actions/runs/51475720448/artifacts/17724884999))|
| Changeset  |https://github.com/php/php-src/compare/d8f7b49e39..8cbf807a29|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39364|0.39541|0.00028|0.07%|0.39402|0.00%|0.39394|0.00%|2.822|0.000|1.000|26.73 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/d8f7b49e39)|0.37910|0.38027|0.00031|0.08%|0.37964|-3.65%|0.37958|-3.64%|0.431|8.614|0.000|26.23 MB|
|[PHP - master](https://github.com/php/php-src/commit/8cbf807a29)|0.37873|0.37982|0.00026|0.07%|0.37913|-3.78%|0.37909|-3.77%|0.563|8.614|0.000|26.27 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8cbf807a29)|0.35179|0.35501|0.00049|0.14%|0.35383|-10.20%|0.35383|-10.18%|-1.255|8.614|0.000|26.34 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67186|0.68387|0.00169|0.25%|0.67297|0.00%|0.67256|0.00%|5.693|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/d8f7b49e39)|0.67406|0.67788|0.00078|0.12%|0.67489|0.29%|0.67463|0.31%|2.009|-7.980|0.000|26.42 MB|
|[PHP - master](https://github.com/php/php-src/commit/8cbf807a29)|0.67428|0.68296|0.00119|0.18%|0.67505|0.31%|0.67484|0.34%|6.190|-7.986|0.000|26.39 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8cbf807a29)|0.64729|0.66114|0.00206|0.32%|0.64828|-3.67%|0.64791|-3.66%|5.589|8.614|0.000|26.33 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58702|0.59036|0.00081|0.14%|0.58865|0.00%|0.58880|0.00%|-0.230|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/d8f7b49e39)|0.58537|0.58785|0.00037|0.06%|0.58605|-0.44%|0.58598|-0.48%|2.311|8.552|0.000|26.34 MB|
|[PHP - master](https://github.com/php/php-src/commit/8cbf807a29)|0.58577|0.59260|0.00107|0.18%|0.58671|-0.33%|0.58636|-0.41%|3.717|7.725|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8cbf807a29)|0.51450|0.52295|0.00122|0.24%|0.51545|-12.44%|0.51515|-12.51%|5.046|8.614|0.000|26.38 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44317|0.44571|0.00056|0.13%|0.44444|0.00%|0.44443|0.00%|0.218|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/d8f7b49e39)|0.44707|0.44969|0.00058|0.13%|0.44823|0.85%|0.44811|0.83%|0.480|-8.614|0.000|26.34 MB|
|[PHP - master](https://github.com/php/php-src/commit/8cbf807a29)|0.44690|0.45002|0.00079|0.18%|0.44848|0.91%|0.44823|0.86%|0.230|-8.614|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8cbf807a29)|0.14276|0.14460|0.00035|0.25%|0.14327|-67.76%|0.14320|-67.78%|1.268|8.614|0.000|26.38 MB|
