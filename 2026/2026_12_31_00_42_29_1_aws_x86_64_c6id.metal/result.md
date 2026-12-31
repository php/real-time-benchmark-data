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
| Time          |2026-12-31 00:42:29 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/52872591721 ([Artifacts](https://github.com/php/php-src/actions/runs/52872591721/artifacts/18292084955))|
| Changeset  |https://github.com/php/php-src/compare/47d993f1b9..8883eab4a3|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39760|0.39997|0.00077|0.19%|0.39839|0.00%|0.39800|0.00%|0.869|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/47d993f1b9)|0.38207|0.38374|0.00031|0.08%|0.38257|-3.97%|0.38254|-3.88%|1.382|8.614|0.000|25.88 MB|
|[PHP - master](https://github.com/php/php-src/commit/8883eab4a3)|0.38419|0.38543|0.00029|0.07%|0.38469|-3.44%|0.38469|-3.34%|0.631|8.614|0.000|26.28 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8883eab4a3)|0.35313|0.35467|0.00029|0.08%|0.35369|-11.22%|0.35363|-11.15%|0.963|8.614|0.000|26.34 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67807|0.70129|0.00566|0.83%|0.68124|0.00%|0.67883|0.00%|2.588|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/47d993f1b9)|0.68074|0.68278|0.00047|0.07%|0.68145|0.03%|0.68131|0.37%|1.066|-5.294|0.000|26.03 MB|
|[PHP - master](https://github.com/php/php-src/commit/8883eab4a3)|0.68534|0.68749|0.00040|0.06%|0.68590|0.68%|0.68585|1.04%|1.975|-6.422|0.000|26.34 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8883eab4a3)|0.65116|0.65430|0.00056|0.09%|0.65172|-4.33%|0.65161|-4.01%|2.830|8.614|0.000|26.32 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59079|0.59467|0.00080|0.13%|0.59230|0.00%|0.59226|0.00%|0.790|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/47d993f1b9)|0.58861|0.59079|0.00055|0.09%|0.58945|-0.48%|0.58938|-0.49%|0.878|8.607|0.000|26.58 MB|
|[PHP - master](https://github.com/php/php-src/commit/8883eab4a3)|0.59357|0.60021|0.00099|0.17%|0.59456|0.38%|0.59429|0.34%|4.154|-8.117|0.000|26.26 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8883eab4a3)|0.52152|0.52379|0.00041|0.08%|0.52211|-11.85%|0.52204|-11.86%|1.459|8.614|0.000|26.30 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44387|0.44828|0.00076|0.17%|0.44478|0.00%|0.44464|0.00%|2.235|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/47d993f1b9)|0.44736|0.45052|0.00071|0.16%|0.44916|0.98%|0.44913|1.01%|-0.364|-8.579|0.000|26.58 MB|
|[PHP - master](https://github.com/php/php-src/commit/8883eab4a3)|0.44795|0.45046|0.00060|0.13%|0.44922|1.00%|0.44922|1.03%|0.164|-8.593|0.000|26.26 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/8883eab4a3)|0.14308|0.14473|0.00029|0.20%|0.14367|-67.70%|0.14364|-67.69%|0.825|8.614|0.000|26.30 MB|
