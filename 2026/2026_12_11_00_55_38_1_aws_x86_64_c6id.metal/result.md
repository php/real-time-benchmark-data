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
| Time          |2026-12-11 00:55:38 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/48685717323 ([Artifacts](https://github.com/php/php-src/actions/runs/48685717323/artifacts/16476498361))|
| Changeset  |https://github.com/php/php-src/compare/f549e5bbc6..303c3ebfec|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39737|0.39816|0.00018|0.05%|0.39769|0.00%|0.39768|0.00%|0.448|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/f549e5bbc6)|0.38053|0.38200|0.00033|0.09%|0.38110|-4.17%|0.38104|-4.18%|0.807|8.614|0.000|25.92 MB|
|[PHP - master](https://github.com/php/php-src/commit/303c3ebfec)|0.38206|0.38389|0.00033|0.09%|0.38294|-3.71%|0.38294|-3.71%|0.484|8.614|0.000|25.88 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/303c3ebfec)|0.35290|0.35464|0.00033|0.09%|0.35340|-11.14%|0.35336|-11.15%|1.339|8.614|0.000|26.33 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67676|0.68693|0.00188|0.28%|0.67777|0.00%|0.67717|0.00%|4.005|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/f549e5bbc6)|0.68005|0.68281|0.00044|0.06%|0.68058|0.42%|0.68051|0.49%|2.851|-7.807|0.000|26.42 MB|
|[PHP - master](https://github.com/php/php-src/commit/303c3ebfec)|0.67925|0.68139|0.00042|0.06%|0.67979|0.30%|0.67966|0.37%|1.682|-7.607|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/303c3ebfec)|0.64863|0.65211|0.00066|0.10%|0.64945|-4.18%|0.64938|-4.10%|1.803|8.614|0.000|26.48 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59089|0.59522|0.00084|0.14%|0.59227|0.00%|0.59213|0.00%|1.005|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/f549e5bbc6)|0.59115|0.59707|0.00094|0.16%|0.59181|-0.08%|0.59159|-0.09%|4.222|3.830|0.000|26.35 MB|
|[PHP - master](https://github.com/php/php-src/commit/303c3ebfec)|0.59041|0.59396|0.00074|0.12%|0.59117|-0.18%|0.59094|-0.20%|2.175|6.494|0.000|26.30 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/303c3ebfec)|0.51727|0.52555|0.00118|0.23%|0.51810|-12.52%|0.51783|-12.55%|5.353|8.614|0.000|26.35 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44343|0.44605|0.00061|0.14%|0.44469|0.00%|0.44469|0.00%|0.282|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/f549e5bbc6)|0.44832|0.45188|0.00075|0.17%|0.45017|1.23%|0.45019|1.24%|-0.159|-8.614|0.000|26.37 MB|
|[PHP - master](https://github.com/php/php-src/commit/303c3ebfec)|0.44922|0.45418|0.00077|0.17%|0.45062|1.33%|0.45045|1.29%|1.883|-8.614|0.000|26.32 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/303c3ebfec)|0.14796|0.15258|0.00088|0.59%|0.14874|-66.55%|0.14848|-66.61%|2.574|8.614|0.000|26.37 MB|
