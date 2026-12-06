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
| Time          |2026-12-06 00:49:38 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/47589773703 ([Artifacts](https://github.com/php/php-src/actions/runs/47589773703/artifacts/15963273016))|
| Changeset  |https://github.com/php/php-src/compare/836817fe28..4c4e4b747f|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39745|0.39991|0.00070|0.17%|0.39812|0.00%|0.39783|0.00%|1.350|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/836817fe28)|0.38191|0.38581|0.00057|0.15%|0.38243|-3.94%|0.38232|-3.90%|4.597|8.614|0.000|25.94 MB|
|[PHP - master](https://github.com/php/php-src/commit/4c4e4b747f)|0.37998|0.38109|0.00023|0.06%|0.38034|-4.47%|0.38030|-4.41%|0.979|8.614|0.000|25.95 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4c4e4b747f)|0.35327|0.35511|0.00043|0.12%|0.35395|-11.09%|0.35391|-11.04%|0.602|8.614|0.000|25.94 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67631|0.68191|0.00087|0.13%|0.67702|0.00%|0.67680|0.00%|3.978|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/836817fe28)|0.67621|0.68101|0.00069|0.10%|0.67680|-0.03%|0.67669|-0.02%|4.881|1.920|0.055|26.44 MB|
|[PHP - master](https://github.com/php/php-src/commit/4c4e4b747f)|0.67888|0.68249|0.00068|0.10%|0.67953|0.37%|0.67935|0.38%|3.230|-8.283|0.000|26.44 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4c4e4b747f)|0.64687|0.65310|0.00084|0.13%|0.64756|-4.35%|0.64748|-4.33%|5.986|8.614|0.000|26.44 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59039|0.59349|0.00074|0.12%|0.59215|0.00%|0.59219|0.00%|-0.369|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/836817fe28)|0.59056|0.59286|0.00043|0.07%|0.59121|-0.16%|0.59117|-0.17%|1.479|6.208|0.000|26.31 MB|
|[PHP - master](https://github.com/php/php-src/commit/4c4e4b747f)|0.58959|0.59284|0.00059|0.10%|0.59033|-0.31%|0.59017|-0.34%|2.418|7.942|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4c4e4b747f)|0.51692|0.51964|0.00049|0.09%|0.51753|-12.60%|0.51740|-12.63%|2.834|8.614|0.000|26.25 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44340|0.44640|0.00057|0.13%|0.44475|0.00%|0.44465|0.00%|0.550|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/836817fe28)|0.44869|0.45204|0.00076|0.17%|0.45031|1.25%|0.45028|1.27%|0.069|-8.614|0.000|26.31 MB|
|[PHP - master](https://github.com/php/php-src/commit/4c4e4b747f)|0.44770|0.45163|0.00081|0.18%|0.44919|1.00%|0.44920|1.02%|0.455|-8.614|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4c4e4b747f)|0.14547|0.14999|0.00060|0.41%|0.14616|-67.14%|0.14607|-67.15%|5.460|8.614|0.000|26.25 MB|
