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
| Time          |2026-12-03 01:04:57 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/47008487058 ([Artifacts](https://github.com/php/php-src/actions/runs/47008487058/artifacts/15676161068))|
| Changeset  |https://github.com/php/php-src/compare/6092e93413..07aabe3a20|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39751|0.39971|0.00078|0.20%|0.39821|0.00%|0.39776|0.00%|0.853|0.000|1.000|26.73 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6092e93413)|0.38294|0.38489|0.00034|0.09%|0.38341|-3.72%|0.38332|-3.63%|2.019|8.614|0.000|25.91 MB|
|[PHP - master](https://github.com/php/php-src/commit/07aabe3a20)|0.38238|0.38320|0.00020|0.05%|0.38285|-3.86%|0.38286|-3.74%|-0.271|8.614|0.000|25.91 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/07aabe3a20)|0.35282|0.35444|0.00031|0.09%|0.35342|-11.25%|0.35335|-11.16%|1.001|8.614|0.000|26.40 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67665|0.69419|0.00297|0.44%|0.67834|0.00%|0.67748|0.00%|4.222|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6092e93413)|0.68583|0.68883|0.00050|0.07%|0.68684|1.25%|0.68679|1.37%|1.610|-7.931|0.000|26.50 MB|
|[PHP - master](https://github.com/php/php-src/commit/07aabe3a20)|0.67778|0.68034|0.00054|0.08%|0.67903|0.10%|0.67894|0.22%|0.545|-6.470|0.000|26.30 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/07aabe3a20)|0.64650|0.64840|0.00036|0.06%|0.64715|-4.60%|0.64707|-4.49%|1.013|8.614|0.000|26.42 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59127|0.59377|0.00064|0.11%|0.59247|0.00%|0.59247|0.00%|0.192|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6092e93413)|0.59167|0.59450|0.00056|0.09%|0.59233|-0.03%|0.59220|-0.05%|2.575|1.648|0.099|26.38 MB|
|[PHP - master](https://github.com/php/php-src/commit/07aabe3a20)|0.59079|0.59337|0.00055|0.09%|0.59156|-0.15%|0.59142|-0.18%|1.937|6.535|0.000|26.36 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/07aabe3a20)|0.51851|0.52101|0.00042|0.08%|0.51927|-12.35%|0.51923|-12.36%|2.218|8.614|0.000|26.36 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44352|0.44616|0.00058|0.13%|0.44463|0.00%|0.44456|0.00%|0.312|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6092e93413)|0.45124|0.45400|0.00066|0.15%|0.45275|1.83%|0.45279|1.85%|-0.355|-8.614|0.000|26.38 MB|
|[PHP - master](https://github.com/php/php-src/commit/07aabe3a20)|0.45102|0.46518|0.00190|0.42%|0.45340|1.97%|0.45325|1.95%|4.977|-8.614|0.000|26.36 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/07aabe3a20)|0.14894|0.15318|0.00077|0.51%|0.14954|-66.37%|0.14935|-66.40%|4.098|8.614|0.000|26.36 MB|
