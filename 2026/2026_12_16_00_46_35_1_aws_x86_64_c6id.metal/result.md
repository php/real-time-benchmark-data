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
| Time          |2026-12-16 00:46:35 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/49686504126 ([Artifacts](https://github.com/php/php-src/actions/runs/49686504126/artifacts/16950608269))|
| Changeset  |https://github.com/php/php-src/compare/6e03759cee..70003b4ac2|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39747|0.39812|0.00014|0.04%|0.39774|0.00%|0.39775|0.00%|0.230|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6e03759cee)|0.38449|0.38542|0.00020|0.05%|0.38490|-3.23%|0.38490|-3.23%|0.227|8.614|0.000|26.31 MB|
|[PHP - master](https://github.com/php/php-src/commit/70003b4ac2)|0.38312|0.38449|0.00026|0.07%|0.38371|-3.53%|0.38370|-3.53%|0.690|8.614|0.000|25.85 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/70003b4ac2)|0.35198|0.35338|0.00027|0.08%|0.35240|-11.40%|0.35240|-11.40%|1.125|8.614|0.000|26.37 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67612|0.69771|0.00297|0.44%|0.67732|0.00%|0.67686|0.00%|6.870|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6e03759cee)|0.67838|0.68307|0.00084|0.12%|0.67904|0.25%|0.67881|0.29%|3.302|-8.269|0.000|26.44 MB|
|[PHP - master](https://github.com/php/php-src/commit/70003b4ac2)|0.68191|0.68705|0.00096|0.14%|0.68371|0.94%|0.68357|0.99%|0.836|-8.269|0.000|26.40 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/70003b4ac2)|0.64450|0.64819|0.00062|0.10%|0.64514|-4.75%|0.64496|-4.71%|3.066|8.614|0.000|26.48 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59095|0.59387|0.00075|0.13%|0.59222|0.00%|0.59217|0.00%|0.381|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6e03759cee)|0.59073|0.59303|0.00047|0.08%|0.59139|-0.14%|0.59130|-0.15%|1.404|5.743|0.000|26.53 MB|
|[PHP - master](https://github.com/php/php-src/commit/70003b4ac2)|0.59016|0.59317|0.00058|0.10%|0.59099|-0.21%|0.59083|-0.22%|2.118|7.235|0.000|26.31 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/70003b4ac2)|0.51737|0.51969|0.00054|0.10%|0.51802|-12.53%|0.51788|-12.54%|1.663|8.614|0.000|26.40 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44363|0.44640|0.00065|0.15%|0.44477|0.00%|0.44470|0.00%|0.532|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6e03759cee)|0.44784|0.45022|0.00059|0.13%|0.44923|1.00%|0.44917|1.00%|-0.153|-8.614|0.000|26.55 MB|
|[PHP - master](https://github.com/php/php-src/commit/70003b4ac2)|0.44780|0.45052|0.00065|0.15%|0.44897|0.94%|0.44877|0.92%|0.580|-8.614|0.000|26.33 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/70003b4ac2)|0.14495|0.14974|0.00076|0.52%|0.14549|-67.29%|0.14535|-67.32%|4.342|8.614|0.000|26.42 MB|
