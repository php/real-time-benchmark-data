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
| Time          |2026-12-21 00:54:00 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/50703818603 ([Artifacts](https://github.com/php/php-src/actions/runs/50703818603/artifacts/17398847845))|
| Changeset  |https://github.com/php/php-src/compare/e56e299109..b298182afd|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39353|0.39467|0.00019|0.05%|0.39402|0.00%|0.39400|0.00%|0.502|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/e56e299109)|0.37874|0.37972|0.00022|0.06%|0.37919|-3.76%|0.37917|-3.77%|0.243|8.614|0.000|26.27 MB|
|[PHP - master](https://github.com/php/php-src/commit/b298182afd)|0.37921|0.38071|0.00027|0.07%|0.37981|-3.60%|0.37982|-3.60%|0.622|8.614|0.000|26.30 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/b298182afd)|0.34815|0.34932|0.00023|0.07%|0.34853|-11.54%|0.34848|-11.56%|1.165|8.614|0.000|26.32 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67162|0.71653|0.00675|1.00%|0.67390|0.00%|0.67219|0.00%|5.626|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/e56e299109)|0.67373|0.68230|0.00122|0.18%|0.67460|0.10%|0.67438|0.33%|5.417|-7.097|0.000|26.43 MB|
|[PHP - master](https://github.com/php/php-src/commit/b298182afd)|0.67389|0.67940|0.00078|0.12%|0.67464|0.11%|0.67452|0.35%|4.868|-7.170|0.000|26.42 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/b298182afd)|0.64526|0.65148|0.00098|0.15%|0.64598|-4.14%|0.64575|-3.93%|4.397|8.614|0.000|26.38 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58731|0.59065|0.00076|0.13%|0.58866|0.00%|0.58866|0.00%|0.625|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/e56e299109)|0.58456|0.58706|0.00048|0.08%|0.58531|-0.57%|0.58518|-0.59%|2.072|8.614|0.000|26.42 MB|
|[PHP - master](https://github.com/php/php-src/commit/b298182afd)|0.58572|0.58918|0.00081|0.14%|0.58668|-0.34%|0.58644|-0.38%|1.762|7.594|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/b298182afd)|0.51476|0.51730|0.00044|0.08%|0.51536|-12.45%|0.51523|-12.47%|2.102|8.614|0.000|26.43 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44339|0.44606|0.00070|0.16%|0.44459|0.00%|0.44460|0.00%|0.416|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/e56e299109)|0.44798|0.45095|0.00060|0.13%|0.44907|1.01%|0.44914|1.02%|0.491|-8.614|0.000|26.42 MB|
|[PHP - master](https://github.com/php/php-src/commit/b298182afd)|0.44940|0.45253|0.00059|0.13%|0.45057|1.34%|0.45051|1.33%|0.575|-8.614|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/b298182afd)|0.14393|0.14573|0.00039|0.27%|0.14438|-67.53%|0.14428|-67.55%|1.948|8.614|0.000|26.43 MB|
