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
| Time          |2026-12-20 00:42:57 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/50560795374 ([Artifacts](https://github.com/php/php-src/actions/runs/50560795374/artifacts/17340890367))|
| Changeset  |https://github.com/php/php-src/compare/f94e9ce746..e56e299109|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39376|0.39618|0.00037|0.09%|0.39410|0.00%|0.39402|0.00%|3.945|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/f94e9ce746)|0.37891|0.38200|0.00046|0.12%|0.37960|-3.68%|0.37958|-3.67%|3.014|8.614|0.000|26.26 MB|
|[PHP - master](https://github.com/php/php-src/commit/e56e299109)|0.37896|0.38006|0.00026|0.07%|0.37934|-3.75%|0.37931|-3.73%|1.049|8.614|0.000|26.27 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/e56e299109)|0.34747|0.34863|0.00026|0.07%|0.34801|-11.69%|0.34801|-11.68%|0.232|8.614|0.000|26.28 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67240|0.69336|0.00453|0.67%|0.67480|0.00%|0.67300|0.00%|2.819|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/f94e9ce746)|0.67223|0.67878|0.00135|0.20%|0.67339|-0.21%|0.67304|0.01%|3.074|0.817|0.414|26.42 MB|
|[PHP - master](https://github.com/php/php-src/commit/e56e299109)|0.67332|0.67574|0.00051|0.08%|0.67401|-0.12%|0.67389|0.13%|1.539|-4.409|0.000|26.42 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/e56e299109)|0.64572|0.64766|0.00037|0.06%|0.64635|-4.22%|0.64629|-3.97%|1.101|8.614|0.000|26.38 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58667|0.59063|0.00088|0.15%|0.58838|0.00%|0.58832|0.00%|0.778|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/f94e9ce746)|0.58444|0.58649|0.00041|0.07%|0.58510|-0.56%|0.58502|-0.56%|1.226|8.614|0.000|26.38 MB|
|[PHP - master](https://github.com/php/php-src/commit/e56e299109)|0.58380|0.59108|0.00110|0.19%|0.58493|-0.59%|0.58468|-0.62%|4.145|8.214|0.000|26.39 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/e56e299109)|0.51351|0.51677|0.00064|0.12%|0.51428|-12.59%|0.51412|-12.61%|2.471|8.614|0.000|26.42 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44344|0.44632|0.00061|0.14%|0.44459|0.00%|0.44445|0.00%|0.740|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/f94e9ce746)|0.44751|0.44996|0.00054|0.12%|0.44856|0.89%|0.44846|0.90%|0.500|-8.614|0.000|26.38 MB|
|[PHP - master](https://github.com/php/php-src/commit/e56e299109)|0.44782|0.44990|0.00055|0.12%|0.44891|0.97%|0.44895|1.01%|0.038|-8.614|0.000|26.39 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/e56e299109)|0.14374|0.14455|0.00020|0.14%|0.14417|-67.57%|0.14417|-67.56%|-0.078|8.614|0.000|26.42 MB|
