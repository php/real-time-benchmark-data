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
| Time          |2026-12-10 00:56:27 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/48444080571 ([Artifacts](https://github.com/php/php-src/actions/runs/48444080571/artifacts/16356046759))|
| Changeset  |https://github.com/php/php-src/compare/8a31a1389a..f549e5bbc6|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39733|0.40061|0.00089|0.22%|0.39822|0.00%|0.39777|0.00%|1.104|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8a31a1389a)|0.38177|0.38289|0.00025|0.07%|0.38223|-4.02%|0.38221|-3.91%|0.432|8.614|0.000|25.91 MB|
|[PHP - master](https://github.com/php/php-src/commit/f549e5bbc6)|0.38055|0.38185|0.00025|0.07%|0.38113|-4.29%|0.38109|-4.19%|0.391|8.614|0.000|25.89 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/f549e5bbc6)|0.35213|0.35363|0.00033|0.09%|0.35283|-11.40%|0.35283|-11.30%|0.179|8.614|0.000|26.38 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67657|0.67870|0.00049|0.07%|0.67726|0.00%|0.67718|0.00%|1.106|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8a31a1389a)|0.68068|0.68184|0.00027|0.04%|0.68111|0.57%|0.68109|0.58%|0.796|-8.614|0.000|26.42 MB|
|[PHP - master](https://github.com/php/php-src/commit/f549e5bbc6)|0.68002|0.68171|0.00032|0.05%|0.68059|0.49%|0.68054|0.50%|1.580|-8.614|0.000|26.42 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/f549e5bbc6)|0.64829|0.65002|0.00045|0.07%|0.64888|-4.19%|0.64876|-4.20%|1.128|8.614|0.000|26.41 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59156|0.59488|0.00083|0.14%|0.59279|0.00%|0.59261|0.00%|0.663|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8a31a1389a)|0.59046|0.59316|0.00056|0.09%|0.59119|-0.27%|0.59102|-0.27%|1.989|7.790|0.000|26.36 MB|
|[PHP - master](https://github.com/php/php-src/commit/f549e5bbc6)|0.59093|0.59370|0.00053|0.09%|0.59165|-0.19%|0.59153|-0.18%|2.427|7.121|0.000|26.34 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/f549e5bbc6)|0.51863|0.52760|0.00128|0.25%|0.51934|-12.39%|0.51906|-12.41%|5.746|8.614|0.000|26.28 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44316|0.44772|0.00079|0.18%|0.44470|0.00%|0.44465|0.00%|1.037|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/8a31a1389a)|0.44856|0.45169|0.00069|0.15%|0.44982|1.15%|0.44984|1.17%|0.320|-8.614|0.000|26.36 MB|
|[PHP - master](https://github.com/php/php-src/commit/f549e5bbc6)|0.44869|0.45216|0.00073|0.16%|0.45051|1.30%|0.45044|1.30%|-0.078|-8.614|0.000|26.34 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/f549e5bbc6)|0.14823|0.15085|0.00047|0.31%|0.14863|-66.58%|0.14857|-66.59%|3.697|8.614|0.000|26.28 MB|
