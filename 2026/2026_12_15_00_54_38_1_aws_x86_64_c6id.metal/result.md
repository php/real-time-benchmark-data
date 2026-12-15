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
| Time          |2026-12-15 00:54:38 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/49433368173 ([Artifacts](https://github.com/php/php-src/actions/runs/49433368173/artifacts/16832462297))|
| Changeset  |https://github.com/php/php-src/compare/6094d0dd91..6e03759cee|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39741|0.39853|0.00020|0.05%|0.39769|0.00%|0.39767|0.00%|1.712|0.000|1.000|26.73 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6094d0dd91)|0.38285|0.38494|0.00037|0.10%|0.38351|-3.57%|0.38345|-3.58%|1.597|8.614|0.000|25.85 MB|
|[PHP - master](https://github.com/php/php-src/commit/6e03759cee)|0.38458|0.38590|0.00028|0.07%|0.38504|-3.18%|0.38508|-3.17%|0.611|8.614|0.000|26.30 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6e03759cee)|0.35393|0.35667|0.00066|0.19%|0.35552|-10.60%|0.35553|-10.60%|-0.344|8.614|0.000|26.42 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67621|0.67786|0.00044|0.07%|0.67681|0.00%|0.67667|0.00%|0.726|0.000|1.000|26.88 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6094d0dd91)|0.68195|0.68418|0.00042|0.06%|0.68293|0.90%|0.68291|0.92%|0.366|-8.614|0.000|26.41 MB|
|[PHP - master](https://github.com/php/php-src/commit/6e03759cee)|0.67771|0.68592|0.00118|0.17%|0.67840|0.24%|0.67812|0.21%|5.701|-8.586|0.000|26.44 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6e03759cee)|0.64608|0.64861|0.00047|0.07%|0.64700|-4.41%|0.64689|-4.40%|1.193|8.614|0.000|26.42 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59076|0.59496|0.00083|0.14%|0.59238|0.00%|0.59222|0.00%|0.467|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6094d0dd91)|0.59264|0.59436|0.00037|0.06%|0.59327|0.15%|0.59325|0.17%|0.908|-5.815|0.000|26.33 MB|
|[PHP - master](https://github.com/php/php-src/commit/6e03759cee)|0.59072|0.59376|0.00051|0.09%|0.59146|-0.16%|0.59137|-0.14%|2.455|5.967|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6e03759cee)|0.51794|0.52025|0.00036|0.07%|0.51851|-12.47%|0.51841|-12.46%|2.619|8.614|0.000|26.53 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44366|0.44649|0.00074|0.17%|0.44485|0.00%|0.44477|0.00%|0.467|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6094d0dd91)|0.44968|0.45254|0.00057|0.13%|0.45091|1.36%|0.45093|1.38%|0.177|-8.614|0.000|26.33 MB|
|[PHP - master](https://github.com/php/php-src/commit/6e03759cee)|0.44836|0.45164|0.00071|0.16%|0.44972|1.09%|0.44963|1.09%|0.448|-8.614|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6e03759cee)|0.14518|0.14868|0.00061|0.42%|0.14583|-67.22%|0.14571|-67.24%|3.773|8.614|0.000|26.53 MB|
