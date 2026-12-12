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
| Time          |2026-12-12 00:55:45 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/48909196495 ([Artifacts](https://github.com/php/php-src/actions/runs/48909196495/artifacts/16590426766))|
| Changeset  |https://github.com/php/php-src/compare/303c3ebfec..6094d0dd91|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39728|0.39814|0.00019|0.05%|0.39776|0.00%|0.39775|0.00%|-0.173|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/303c3ebfec)|0.38201|0.38366|0.00034|0.09%|0.38271|-3.78%|0.38270|-3.78%|0.656|8.614|0.000|25.84 MB|
|[PHP - master](https://github.com/php/php-src/commit/6094d0dd91)|0.38308|0.38462|0.00030|0.08%|0.38359|-3.56%|0.38355|-3.57%|1.018|8.614|0.000|25.86 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6094d0dd91)|0.35632|0.35999|0.00052|0.15%|0.35699|-10.25%|0.35696|-10.25%|3.916|8.614|0.000|26.35 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67564|0.69088|0.00213|0.31%|0.67694|0.00%|0.67647|0.00%|5.963|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/303c3ebfec)|0.67887|0.68381|0.00075|0.11%|0.67957|0.39%|0.67940|0.43%|3.827|-8.049|0.000|25.94 MB|
|[PHP - master](https://github.com/php/php-src/commit/6094d0dd91)|0.68199|0.68447|0.00049|0.07%|0.68288|0.88%|0.68282|0.94%|0.949|-8.269|0.000|26.39 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6094d0dd91)|0.64812|0.65752|0.00130|0.20%|0.64890|-4.14%|0.64870|-4.11%|6.212|8.614|0.000|26.50 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59119|0.59471|0.00089|0.15%|0.59252|0.00%|0.59252|0.00%|0.558|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/303c3ebfec)|0.59014|0.59685|0.00100|0.17%|0.59098|-0.26%|0.59075|-0.30%|4.417|7.490|0.000|26.30 MB|
|[PHP - master](https://github.com/php/php-src/commit/6094d0dd91)|0.59277|0.59575|0.00069|0.12%|0.59363|0.19%|0.59349|0.16%|1.778|-6.049|0.000|26.31 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6094d0dd91)|0.51802|0.52068|0.00057|0.11%|0.51891|-12.42%|0.51874|-12.45%|1.492|8.614|0.000|26.37 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44285|0.44640|0.00057|0.13%|0.44453|0.00%|0.44449|0.00%|0.179|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/303c3ebfec)|0.44907|0.45183|0.00066|0.15%|0.45034|1.31%|0.45029|1.31%|0.117|-8.614|0.000|26.30 MB|
|[PHP - master](https://github.com/php/php-src/commit/6094d0dd91)|0.44899|0.45446|0.00094|0.21%|0.45035|1.31%|0.45018|1.28%|2.251|-8.614|0.000|26.31 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6094d0dd91)|0.14799|0.15035|0.00059|0.40%|0.14863|-66.56%|0.14846|-66.60%|2.096|8.614|0.000|26.37 MB|
