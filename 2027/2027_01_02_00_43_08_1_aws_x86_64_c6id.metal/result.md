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
| Time          |2027-01-02 00:43:08 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/53224572954 ([Artifacts](https://github.com/php/php-src/actions/runs/53224572954/artifacts/18435694697))|
| Changeset  |https://github.com/php/php-src/compare/38a986fb50..a0c7495593|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39404|0.39663|0.00064|0.16%|0.39478|0.00%|0.39452|0.00%|1.701|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/38a986fb50)|0.38012|0.38373|0.00050|0.13%|0.38082|-3.53%|0.38077|-3.49%|4.088|8.614|0.000|26.26 MB|
|[PHP - master](https://github.com/php/php-src/commit/a0c7495593)|0.38016|0.38135|0.00028|0.07%|0.38060|-3.59%|0.38061|-3.53%|0.952|8.614|0.000|25.87 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/a0c7495593)|0.34985|0.35225|0.00052|0.15%|0.35068|-11.17%|0.35057|-11.14%|0.845|8.614|0.000|26.34 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67284|0.69872|0.00588|0.87%|0.67620|0.00%|0.67400|0.00%|2.441|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/38a986fb50)|0.67809|0.68023|0.00043|0.06%|0.67885|0.39%|0.67880|0.71%|1.102|-5.539|0.000|26.23 MB|
|[PHP - master](https://github.com/php/php-src/commit/a0c7495593)|0.67704|0.68460|0.00104|0.15%|0.67770|0.22%|0.67754|0.52%|6.175|-5.539|0.000|26.29 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/a0c7495593)|0.64640|0.65252|0.00085|0.13%|0.64698|-4.32%|0.64681|-4.03%|5.741|8.614|0.000|26.26 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58825|0.59258|0.00097|0.16%|0.58979|0.00%|0.58966|0.00%|0.530|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/38a986fb50)|0.59004|0.59242|0.00061|0.10%|0.59079|0.17%|0.59064|0.16%|1.307|-5.339|0.000|26.28 MB|
|[PHP - master](https://github.com/php/php-src/commit/a0c7495593)|0.59076|0.59535|0.00083|0.14%|0.59170|0.32%|0.59149|0.31%|2.262|-7.690|0.000|26.21 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/a0c7495593)|0.51768|0.52055|0.00053|0.10%|0.51853|-12.08%|0.51842|-12.08%|1.888|8.614|0.000|26.25 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44340|0.44716|0.00069|0.15%|0.44458|0.00%|0.44446|0.00%|1.575|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/38a986fb50)|0.44809|0.45290|0.00085|0.19%|0.44927|1.06%|0.44921|1.07%|1.538|-8.614|0.000|26.28 MB|
|[PHP - master](https://github.com/php/php-src/commit/a0c7495593)|0.44726|0.44976|0.00066|0.15%|0.44850|0.88%|0.44835|0.88%|0.217|-8.614|0.000|26.21 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/a0c7495593)|0.14309|0.14450|0.00034|0.23%|0.14374|-67.67%|0.14372|-67.66%|0.309|8.614|0.000|26.25 MB|
