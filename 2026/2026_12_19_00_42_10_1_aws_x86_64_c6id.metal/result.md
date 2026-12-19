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
| Time          |2026-12-19 00:42:10 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/50419933237 ([Artifacts](https://github.com/php/php-src/actions/runs/50419933237/artifacts/17283156357))|
| Changeset  |https://github.com/php/php-src/compare/2a09c74e25..f94e9ce746|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39728|0.39965|0.00068|0.17%|0.39798|0.00%|0.39773|0.00%|1.426|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/2a09c74e25)|0.38354|0.38481|0.00027|0.07%|0.38414|-3.48%|0.38415|-3.41%|-0.087|8.614|0.000|26.25 MB|
|[PHP - master](https://github.com/php/php-src/commit/f94e9ce746)|0.38280|0.38430|0.00027|0.07%|0.38331|-3.69%|0.38329|-3.63%|0.973|8.614|0.000|26.25 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/f94e9ce746)|0.35238|0.35419|0.00035|0.10%|0.35330|-11.23%|0.35328|-11.18%|0.137|8.614|0.000|26.38 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67598|0.69021|0.00265|0.39%|0.67736|0.00%|0.67664|0.00%|4.101|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/2a09c74e25)|0.67830|0.68085|0.00059|0.09%|0.67914|0.26%|0.67900|0.35%|1.101|-7.456|0.000|26.40 MB|
|[PHP - master](https://github.com/php/php-src/commit/f94e9ce746)|0.67622|0.68643|0.00143|0.21%|0.67709|-0.04%|0.67673|0.01%|5.859|-1.134|0.257|26.40 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/f94e9ce746)|0.64998|0.65129|0.00031|0.05%|0.65064|-3.95%|0.65066|-3.84%|-0.397|8.614|0.000|26.37 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59064|0.59426|0.00085|0.14%|0.59223|0.00%|0.59219|0.00%|0.404|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/2a09c74e25)|0.58874|0.59210|0.00052|0.09%|0.58943|-0.47%|0.58936|-0.48%|3.007|8.455|0.000|26.37 MB|
|[PHP - master](https://github.com/php/php-src/commit/f94e9ce746)|0.58808|0.59087|0.00069|0.12%|0.58882|-0.58%|0.58867|-0.59%|1.968|8.579|0.000|26.36 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/f94e9ce746)|0.51845|0.52162|0.00074|0.14%|0.51943|-12.29%|0.51917|-12.33%|1.697|8.614|0.000|26.40 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44337|0.44606|0.00068|0.15%|0.44470|0.00%|0.44464|0.00%|-0.022|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/2a09c74e25)|0.44776|0.45038|0.00061|0.14%|0.44885|0.93%|0.44883|0.94%|0.424|-8.614|0.000|26.39 MB|
|[PHP - master](https://github.com/php/php-src/commit/f94e9ce746)|0.44722|0.45008|0.00065|0.15%|0.44894|0.95%|0.44895|0.97%|-0.499|-8.614|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/f94e9ce746)|0.14396|0.14594|0.00049|0.34%|0.14449|-67.51%|0.14433|-67.54%|1.903|8.614|0.000|26.41 MB|
