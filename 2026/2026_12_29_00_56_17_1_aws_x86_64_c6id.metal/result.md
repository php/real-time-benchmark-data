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
| Time          |2026-12-29 00:56:17 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/52420891537 ([Artifacts](https://github.com/php/php-src/actions/runs/52420891537/artifacts/18104477308))|
| Changeset  |https://github.com/php/php-src/compare/88b531e3a4..fd39caf3c7|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39728|0.39995|0.00073|0.18%|0.39807|0.00%|0.39777|0.00%|1.293|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/88b531e3a4)|0.38163|0.38463|0.00062|0.16%|0.38225|-3.98%|0.38212|-3.93%|2.660|8.614|0.000|26.23 MB|
|[PHP - master](https://github.com/php/php-src/commit/fd39caf3c7)|0.38248|0.38378|0.00031|0.08%|0.38298|-3.79%|0.38298|-3.72%|0.410|8.614|0.000|26.19 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/fd39caf3c7)|0.35332|0.35572|0.00055|0.15%|0.35432|-10.99%|0.35418|-10.96%|0.695|8.614|0.000|26.16 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67746|0.68597|0.00126|0.19%|0.67846|0.00%|0.67824|0.00%|4.643|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/88b531e3a4)|0.68059|0.68400|0.00096|0.14%|0.68197|0.52%|0.68218|0.58%|0.194|-8.207|0.000|26.39 MB|
|[PHP - master](https://github.com/php/php-src/commit/fd39caf3c7)|0.67753|0.68169|0.00094|0.14%|0.67852|0.01%|0.67815|-0.01%|1.547|-0.452|0.652|26.26 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/fd39caf3c7)|0.65112|0.65785|0.00149|0.23%|0.65288|-3.77%|0.65275|-3.76%|1.305|8.614|0.000|26.30 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59081|0.59456|0.00080|0.13%|0.59230|0.00%|0.59220|0.00%|0.330|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/88b531e3a4)|0.58877|0.59173|0.00059|0.10%|0.58968|-0.44%|0.58957|-0.44%|1.762|8.476|0.000|26.29 MB|
|[PHP - master](https://github.com/php/php-src/commit/fd39caf3c7)|0.58915|0.59226|0.00054|0.09%|0.59015|-0.36%|0.59008|-0.36%|1.677|8.293|0.000|26.32 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/fd39caf3c7)|0.51959|0.52179|0.00043|0.08%|0.52024|-12.17%|0.52014|-12.17%|1.812|8.614|0.000|26.37 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44344|0.44785|0.00075|0.17%|0.44463|0.00%|0.44459|0.00%|1.612|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/88b531e3a4)|0.44710|0.45011|0.00073|0.16%|0.44877|0.93%|0.44884|0.96%|-0.472|-8.566|0.000|26.29 MB|
|[PHP - master](https://github.com/php/php-src/commit/fd39caf3c7)|0.44683|0.45022|0.00082|0.18%|0.44851|0.87%|0.44854|0.89%|-0.036|-8.531|0.000|26.32 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/fd39caf3c7)|0.14274|0.14469|0.00028|0.20%|0.14338|-67.75%|0.14336|-67.75%|1.824|8.614|0.000|26.37 MB|
