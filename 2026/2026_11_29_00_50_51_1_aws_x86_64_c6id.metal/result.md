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
| Time          |2026-11-29 00:50:51 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/46208310499 ([Artifacts](https://github.com/php/php-src/actions/runs/46208310499/artifacts/15289702297))|
| Changeset  |https://github.com/php/php-src/compare/98fae34958..45a58adc13|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39738|0.39962|0.00073|0.18%|0.39809|0.00%|0.39773|0.00%|1.040|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/98fae34958)|0.38152|0.38273|0.00027|0.07%|0.38219|-4.00%|0.38219|-3.91%|-0.402|8.614|0.000|25.91 MB|
|[PHP - master](https://github.com/php/php-src/commit/45a58adc13)|0.38191|0.38329|0.00025|0.07%|0.38240|-3.94%|0.38237|-3.86%|0.694|8.614|0.000|25.91 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/45a58adc13)|0.35188|0.35339|0.00029|0.08%|0.35229|-11.50%|0.35225|-11.43%|1.227|8.614|0.000|26.41 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67719|0.69447|0.00335|0.49%|0.67876|0.00%|0.67782|0.00%|4.114|0.000|1.000|26.88 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/98fae34958)|0.68658|0.69075|0.00080|0.12%|0.68780|1.33%|0.68758|1.44%|2.139|-7.924|0.000|26.37 MB|
|[PHP - master](https://github.com/php/php-src/commit/45a58adc13)|0.68784|0.69204|0.00090|0.13%|0.68915|1.53%|0.68901|1.65%|1.501|-7.924|0.000|26.42 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/45a58adc13)|0.65547|0.65754|0.00056|0.09%|0.65635|-3.30%|0.65634|-3.17%|0.497|8.614|0.000|26.42 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59077|0.59461|0.00080|0.13%|0.59220|0.00%|0.59221|0.00%|0.760|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/98fae34958)|0.59000|0.59307|0.00067|0.11%|0.59083|-0.23%|0.59065|-0.26%|2.074|7.180|0.000|26.36 MB|
|[PHP - master](https://github.com/php/php-src/commit/45a58adc13)|0.59014|0.59315|0.00062|0.10%|0.59091|-0.22%|0.59080|-0.24%|2.348|7.214|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/45a58adc13)|0.51712|0.51966|0.00054|0.10%|0.51779|-12.57%|0.51765|-12.59%|1.605|8.614|0.000|26.48 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44357|0.44592|0.00053|0.12%|0.44457|0.00%|0.44449|0.00%|0.484|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/98fae34958)|0.45590|0.45921|0.00059|0.13%|0.45771|2.96%|0.45774|2.98%|-0.292|-8.614|0.000|26.36 MB|
|[PHP - master](https://github.com/php/php-src/commit/45a58adc13)|0.45540|0.45856|0.00070|0.15%|0.45693|2.78%|0.45700|2.81%|-0.019|-8.614|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/45a58adc13)|0.14836|0.15229|0.00086|0.57%|0.14886|-66.52%|0.14865|-66.56%|3.636|8.614|0.000|26.48 MB|
