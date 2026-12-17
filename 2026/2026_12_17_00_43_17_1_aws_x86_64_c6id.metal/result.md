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
| Time          |2026-12-17 00:43:17 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/49943903200 ([Artifacts](https://github.com/php/php-src/actions/runs/49943903200/artifacts/17068107516))|
| Changeset  |https://github.com/php/php-src/compare/70003b4ac2..532f1cf330|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39421|0.39655|0.00038|0.10%|0.39484|0.00%|0.39481|0.00%|3.123|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/70003b4ac2)|0.37986|0.38140|0.00030|0.08%|0.38059|-3.61%|0.38059|-3.60%|-0.041|8.614|0.000|25.82 MB|
|[PHP - master](https://github.com/php/php-src/commit/532f1cf330)|0.37959|0.38081|0.00024|0.06%|0.38011|-3.73%|0.38013|-3.72%|0.618|8.614|0.000|25.88 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/532f1cf330)|0.34803|0.34910|0.00027|0.08%|0.34856|-11.72%|0.34856|-11.71%|0.236|8.614|0.000|26.33 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67253|0.69014|0.00334|0.50%|0.67427|0.00%|0.67322|0.00%|3.702|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/70003b4ac2)|0.67571|0.68413|0.00162|0.24%|0.68032|0.90%|0.68057|1.09%|-1.294|-7.552|0.000|26.41 MB|
|[PHP - master](https://github.com/php/php-src/commit/532f1cf330)|0.67607|0.68316|0.00096|0.14%|0.67702|0.41%|0.67687|0.54%|5.474|-7.518|0.000|26.46 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/532f1cf330)|0.64373|0.64874|0.00071|0.11%|0.64445|-4.42%|0.64428|-4.30%|4.811|8.614|0.000|26.48 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58829|0.59170|0.00082|0.14%|0.58964|0.00%|0.58954|0.00%|0.412|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/70003b4ac2)|0.58764|0.59017|0.00056|0.10%|0.58827|-0.23%|0.58814|-0.24%|1.765|7.425|0.000|26.40 MB|
|[PHP - master](https://github.com/php/php-src/commit/532f1cf330)|0.58698|0.59405|0.00108|0.18%|0.58775|-0.32%|0.58751|-0.34%|4.469|7.725|0.000|26.52 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/532f1cf330)|0.51412|0.51701|0.00059|0.12%|0.51506|-12.65%|0.51488|-12.66%|1.941|8.614|0.000|26.42 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44291|0.44754|0.00082|0.18%|0.44448|0.00%|0.44436|0.00%|1.076|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/70003b4ac2)|0.44767|0.45016|0.00052|0.12%|0.44885|0.98%|0.44885|1.01%|0.295|-8.614|0.000|26.40 MB|
|[PHP - master](https://github.com/php/php-src/commit/532f1cf330)|0.44795|0.45095|0.00070|0.16%|0.44918|1.06%|0.44909|1.06%|0.503|-8.614|0.000|26.52 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/532f1cf330)|0.14483|0.14772|0.00049|0.34%|0.14538|-67.29%|0.14532|-67.30%|3.289|8.614|0.000|26.42 MB|
