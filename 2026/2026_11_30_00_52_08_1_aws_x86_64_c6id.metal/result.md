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
| Time          |2026-11-30 00:52:08 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/46331383445 ([Artifacts](https://github.com/php/php-src/actions/runs/46331383445/artifacts/15339507639))|
| Changeset  |https://github.com/php/php-src/compare/45a58adc13..37705cd8ef|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39751|0.39937|0.00034|0.08%|0.39790|0.00%|0.39780|0.00%|2.288|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/45a58adc13)|0.38198|0.38393|0.00035|0.09%|0.38261|-3.84%|0.38258|-3.83%|1.026|8.614|0.000|25.91 MB|
|[PHP - master](https://github.com/php/php-src/commit/37705cd8ef)|0.38052|0.38277|0.00038|0.10%|0.38113|-4.22%|0.38103|-4.22%|2.065|8.614|0.000|25.91 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/37705cd8ef)|0.35103|0.35248|0.00028|0.08%|0.35155|-11.65%|0.35153|-11.63%|0.971|8.614|0.000|26.40 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67714|0.69495|0.00249|0.37%|0.67812|0.00%|0.67768|0.00%|6.582|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/45a58adc13)|0.68813|0.69066|0.00051|0.07%|0.68911|1.62%|0.68913|1.69%|0.428|-8.269|0.000|26.41 MB|
|[PHP - master](https://github.com/php/php-src/commit/37705cd8ef)|0.67908|0.68461|0.00111|0.16%|0.68017|0.30%|0.67980|0.31%|2.385|-8.014|0.000|26.40 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/37705cd8ef)|0.64730|0.66473|0.00240|0.37%|0.64827|-4.40%|0.64791|-4.39%|6.883|8.614|0.000|26.39 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59058|0.59381|0.00072|0.12%|0.59203|0.00%|0.59203|0.00%|0.261|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/45a58adc13)|0.59042|0.59303|0.00061|0.10%|0.59130|-0.12%|0.59110|-0.16%|1.347|5.046|0.000|26.40 MB|
|[PHP - master](https://github.com/php/php-src/commit/37705cd8ef)|0.58878|0.59190|0.00066|0.11%|0.58976|-0.38%|0.58956|-0.42%|1.427|8.317|0.000|26.39 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/37705cd8ef)|0.51630|0.52512|0.00130|0.25%|0.51739|-12.61%|0.51708|-12.66%|4.586|8.614|0.000|26.45 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44316|0.44607|0.00063|0.14%|0.44473|0.00%|0.44468|0.00%|-0.115|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/45a58adc13)|0.45604|0.47055|0.00198|0.43%|0.45740|2.85%|0.45703|2.78%|6.245|-8.614|0.000|26.40 MB|
|[PHP - master](https://github.com/php/php-src/commit/37705cd8ef)|0.45591|0.45839|0.00059|0.13%|0.45711|2.79%|0.45707|2.79%|0.145|-8.614|0.000|26.39 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/37705cd8ef)|0.14812|0.15188|0.00058|0.39%|0.14875|-66.55%|0.14864|-66.57%|4.091|8.614|0.000|26.45 MB|
