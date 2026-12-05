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
| Time          |2026-12-05 00:46:37 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/47456764791 ([Artifacts](https://github.com/php/php-src/actions/runs/47456764791/artifacts/15906159643))|
| Changeset  |https://github.com/php/php-src/compare/5df48fc8d2..836817fe28|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39760|0.39970|0.00045|0.11%|0.39801|0.00%|0.39790|0.00%|2.737|0.000|1.000|26.73 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/5df48fc8d2)|0.38247|0.38348|0.00024|0.06%|0.38299|-3.77%|0.38299|-3.75%|-0.129|8.614|0.000|26.37 MB|
|[PHP - master](https://github.com/php/php-src/commit/836817fe28)|0.38211|0.38312|0.00023|0.06%|0.38252|-3.89%|0.38251|-3.87%|0.301|8.614|0.000|25.91 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/836817fe28)|0.35339|0.35625|0.00069|0.20%|0.35459|-10.91%|0.35446|-10.92%|0.404|8.614|0.000|26.39 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67844|0.69944|0.00294|0.43%|0.67949|0.00%|0.67894|0.00%|6.657|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/5df48fc8d2)|0.67819|0.68123|0.00048|0.07%|0.67901|-0.07%|0.67891|-0.00%|2.403|0.472|0.637|26.52 MB|
|[PHP - master](https://github.com/php/php-src/commit/836817fe28)|0.67678|0.68353|0.00108|0.16%|0.67747|-0.30%|0.67721|-0.25%|4.695|7.945|0.000|26.44 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/836817fe28)|0.64520|0.65016|0.00082|0.13%|0.64586|-4.95%|0.64564|-4.90%|3.602|8.614|0.000|26.42 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59089|0.59398|0.00082|0.14%|0.59237|0.00%|0.59208|0.00%|0.241|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/5df48fc8d2)|0.59089|0.59404|0.00071|0.12%|0.59182|-0.09%|0.59166|-0.07%|1.879|3.792|0.000|26.38 MB|
|[PHP - master](https://github.com/php/php-src/commit/836817fe28)|0.59033|0.59345|0.00069|0.12%|0.59121|-0.20%|0.59104|-0.18%|1.950|6.518|0.000|26.30 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/836817fe28)|0.51845|0.52143|0.00068|0.13%|0.51938|-12.32%|0.51923|-12.31%|1.693|8.614|0.000|26.42 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44371|0.44776|0.00068|0.15%|0.44469|0.00%|0.44452|0.00%|1.956|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/5df48fc8d2)|0.44884|0.45174|0.00064|0.14%|0.45021|1.24%|0.45015|1.27%|0.347|-8.614|0.000|26.38 MB|
|[PHP - master](https://github.com/php/php-src/commit/836817fe28)|0.44924|0.45388|0.00089|0.20%|0.45071|1.35%|0.45067|1.38%|0.909|-8.614|0.000|26.30 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/836817fe28)|0.14810|0.15034|0.00035|0.23%|0.14858|-66.59%|0.14851|-66.59%|2.786|8.614|0.000|26.42 MB|
