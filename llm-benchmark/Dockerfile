
FROM python:3.13-slim

RUN apt-get update && apt-get install -y git && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone https://github.com/ivanfioravanti/llm_context_benchmarks.git .

RUN pip install --no-cache-dir \
    openai \
    psutil \
    matplotlib \
    numpy \
    tiktoken \
    requests

# Добавляем Bearer-токен в запрос бенчмарка
RUN python - <<'PY'
from pathlib import Path

p = Path("/app/llamacpp_benchmark.py")
s = p.read_text()

if "import os\n" not in s:
    s = s.replace("import argparse\n", "import argparse\nimport os\n", 1)

old = "            json=payload,\n"
new = '            json=payload,\n            headers={"Authorization": "Bearer " + os.environ["STRATA_API_KEY"]},\n'

if old not in s:
    raise SystemExit("Не найден участок requests.post — проверь версию исходника")

s = s.replace(old, new, 1)
p.write_text(s)
PY

RUN python generate_context_files.py pride_and_prejudice.txt --sizes 1,2,4,8,16,32,64,128

RUN mkdir -p /results
VOLUME ["/results"]

ENTRYPOINT ["python", "benchmark.py"]
