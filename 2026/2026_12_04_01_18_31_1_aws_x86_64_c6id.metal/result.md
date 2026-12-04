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
| Time          |2026-12-04 01:18:31 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/47242180174 ([Artifacts](https://github.com/php/php-src/actions/runs/47242180174/artifacts/15794767678))|
| Changeset  |https://github.com/php/php-src/compare/07aabe3a20..5df48fc8d2|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39403|0.39634|0.00068|0.17%|0.39478|0.00%|0.39448|0.00%|1.225|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/07aabe3a20)|0.37913|0.38050|0.00032|0.09%|0.37966|-3.83%|0.37957|-3.78%|1.047|8.614|0.000|25.91 MB|
|[PHP - master](https://github.com/php/php-src/commit/5df48fc8d2)|0.37899|0.37999|0.00023|0.06%|0.37942|-3.89%|0.37937|-3.83%|0.521|8.614|0.000|26.36 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/5df48fc8d2)|0.35033|0.35247|0.00051|0.15%|0.35141|-10.98%|0.35134|-10.94%|0.384|8.614|0.000|26.48 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67248|0.68744|0.00258|0.38%|0.67364|0.00%|0.67286|0.00%|4.072|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/07aabe3a20)|0.67379|0.67608|0.00037|0.05%|0.67421|0.08%|0.67416|0.19%|3.066|-6.718|0.000|26.30 MB|
|[PHP - master](https://github.com/php/php-src/commit/5df48fc8d2)|0.67342|0.67528|0.00040|0.06%|0.67391|0.04%|0.67380|0.14%|1.804|-6.177|0.000|26.50 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/5df48fc8d2)|0.64080|0.64552|0.00067|0.11%|0.64141|-4.78%|0.64122|-4.70%|4.811|8.614|0.000|26.43 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58740|0.59070|0.00078|0.13%|0.58892|0.00%|0.58899|0.00%|0.004|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/07aabe3a20)|0.58774|0.59283|0.00086|0.15%|0.58864|-0.05%|0.58839|-0.10%|2.850|2.144|0.032|26.37 MB|
|[PHP - master](https://github.com/php/php-src/commit/5df48fc8d2)|0.58787|0.59455|0.00139|0.24%|0.58894|0.00%|0.58850|-0.08%|3.211|1.396|0.163|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/5df48fc8d2)|0.51475|0.51745|0.00049|0.10%|0.51534|-12.49%|0.51523|-12.52%|2.453|8.614|0.000|26.74 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44356|0.44651|0.00063|0.14%|0.44460|0.00%|0.44455|0.00%|0.800|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/07aabe3a20)|0.45202|0.45475|0.00071|0.16%|0.45313|1.92%|0.45306|1.91%|0.406|-8.614|0.000|26.37 MB|
|[PHP - master](https://github.com/php/php-src/commit/5df48fc8d2)|0.44881|0.45302|0.00071|0.16%|0.45012|1.24%|0.45000|1.23%|1.481|-8.614|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/5df48fc8d2)|0.14796|0.15029|0.00035|0.24%|0.14845|-66.61%|0.14843|-66.61%|3.185|8.614|0.000|26.74 MB|
