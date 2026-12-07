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
| Time          |2026-12-07 00:50:36 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/47725020025 ([Artifacts](https://github.com/php/php-src/actions/runs/47725020025/artifacts/16020996256))|
| Changeset  |https://github.com/php/php-src/compare/4c4e4b747f..70841cd5a2|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39750|0.39981|0.00064|0.16%|0.39809|0.00%|0.39783|0.00%|1.687|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4c4e4b747f)|0.38012|0.38193|0.00038|0.10%|0.38079|-4.34%|0.38073|-4.30%|0.902|8.614|0.000|25.95 MB|
|[PHP - master](https://github.com/php/php-src/commit/70841cd5a2)|0.38102|0.38276|0.00030|0.08%|0.38147|-4.17%|0.38142|-4.12%|1.829|8.614|0.000|25.93 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/70841cd5a2)|0.35092|0.35205|0.00025|0.07%|0.35155|-11.69%|0.35156|-11.63%|-0.011|8.614|0.000|25.92 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67726|0.68185|0.00069|0.10%|0.67803|0.00%|0.67787|0.00%|3.909|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4c4e4b747f)|0.67950|0.68181|0.00049|0.07%|0.68027|0.33%|0.68018|0.34%|1.580|-8.262|0.000|26.45 MB|
|[PHP - master](https://github.com/php/php-src/commit/70841cd5a2)|0.68061|0.68266|0.00042|0.06%|0.68115|0.46%|0.68100|0.46%|1.848|-8.290|0.000|26.43 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/70841cd5a2)|0.64582|0.65096|0.00072|0.11%|0.64650|-4.65%|0.64642|-4.64%|4.991|8.614|0.000|26.42 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59113|0.59472|0.00084|0.14%|0.59247|0.00%|0.59233|0.00%|0.814|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4c4e4b747f)|0.58978|0.59185|0.00046|0.08%|0.59041|-0.35%|0.59035|-0.33%|1.321|8.428|0.000|26.39 MB|
|[PHP - master](https://github.com/php/php-src/commit/70841cd5a2)|0.59078|0.59835|0.00125|0.21%|0.59191|-0.09%|0.59154|-0.13%|3.400|4.312|0.000|26.42 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/70841cd5a2)|0.51647|0.52628|0.00137|0.26%|0.51762|-12.63%|0.51735|-12.66%|5.338|8.614|0.000|26.30 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44381|0.44881|0.00081|0.18%|0.44486|0.00%|0.44473|0.00%|2.481|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4c4e4b747f)|0.44757|0.45076|0.00071|0.16%|0.44917|0.97%|0.44915|0.99%|-0.089|-8.510|0.000|26.39 MB|
|[PHP - master](https://github.com/php/php-src/commit/70841cd5a2)|0.44818|0.45313|0.00099|0.22%|0.44967|1.08%|0.44957|1.09%|1.128|-8.566|0.000|26.42 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/70841cd5a2)|0.14544|0.14997|0.00064|0.44%|0.14610|-67.16%|0.14600|-67.17%|4.839|8.614|0.000|26.30 MB|
