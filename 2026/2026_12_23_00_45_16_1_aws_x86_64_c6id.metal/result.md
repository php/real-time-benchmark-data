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
| Time          |2026-12-23 00:45:16 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/51211280672 ([Artifacts](https://github.com/php/php-src/actions/runs/51211280672/artifacts/17614122515))|
| Changeset  |https://github.com/php/php-src/compare/640a2bf6d2..d8f7b49e39|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39386|0.39597|0.00038|0.10%|0.39429|0.00%|0.39422|0.00%|2.721|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/640a2bf6d2)|0.37799|0.37975|0.00032|0.08%|0.37874|-3.94%|0.37868|-3.94%|0.755|8.614|0.000|26.24 MB|
|[PHP - master](https://github.com/php/php-src/commit/d8f7b49e39)|0.37942|0.38064|0.00028|0.07%|0.37998|-3.63%|0.37997|-3.62%|0.352|8.614|0.000|26.24 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/d8f7b49e39)|0.34768|0.34916|0.00035|0.10%|0.34823|-11.68%|0.34818|-11.68%|0.826|8.614|0.000|26.31 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67183|0.68263|0.00163|0.24%|0.67274|0.00%|0.67224|0.00%|5.023|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/640a2bf6d2)|0.67644|0.67745|0.00028|0.04%|0.67694|0.62%|0.67695|0.70%|0.142|-8.200|0.000|26.44 MB|
|[PHP - master](https://github.com/php/php-src/commit/d8f7b49e39)|0.67372|0.67519|0.00027|0.04%|0.67411|0.20%|0.67403|0.27%|1.892|-7.924|0.000|26.42 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/d8f7b49e39)|0.64214|0.64703|0.00075|0.12%|0.64291|-4.43%|0.64272|-4.39%|3.770|8.614|0.000|26.37 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58789|0.59137|0.00087|0.15%|0.58928|0.00%|0.58909|0.00%|0.638|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/640a2bf6d2)|0.58655|0.59254|0.00093|0.16%|0.58766|-0.28%|0.58738|-0.29%|3.427|7.438|0.000|26.36 MB|
|[PHP - master](https://github.com/php/php-src/commit/d8f7b49e39)|0.58622|0.58917|0.00064|0.11%|0.58715|-0.36%|0.58707|-0.34%|1.146|8.166|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/d8f7b49e39)|0.51473|0.51652|0.00036|0.07%|0.51536|-12.54%|0.51526|-12.53%|1.039|8.614|0.000|26.41 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44332|0.44627|0.00073|0.16%|0.44464|0.00%|0.44465|0.00%|0.308|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/640a2bf6d2)|0.44703|0.45043|0.00071|0.16%|0.44848|0.86%|0.44849|0.86%|0.570|-8.614|0.000|26.36 MB|
|[PHP - master](https://github.com/php/php-src/commit/d8f7b49e39)|0.44736|0.44976|0.00060|0.13%|0.44854|0.88%|0.44852|0.87%|-0.046|-8.614|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/d8f7b49e39)|0.14276|0.14543|0.00043|0.30%|0.14327|-67.78%|0.14319|-67.80%|2.787|8.614|0.000|26.41 MB|
