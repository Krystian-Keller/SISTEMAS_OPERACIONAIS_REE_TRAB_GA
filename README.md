# Simulacao de Escalonamento de Pods

Projeto em Python para uma disciplina de Sistemas Operacionais. A aplicacao simula um ambiente inspirado no Kubernetes, com um Master, Workers e Pods. O objetivo e comparar um scheduler padrao simplificado com um scheduler customizado que usa mais metricas.

Esta simulacao nao e uma reimplementacao real do `kube-scheduler`. Ela apenas representa, de forma academica e simplificada, a ideia de um Master escolhendo em quais Workers os Pods devem ser alocados conforme recursos disponiveis.

## Estrutura

```text
app/
  main.py
  metrics.py
  models.py
  schedulers.py
  simulation.py
  statistics.py
grafana/
  dashboards/
  provisioning/
Dockerfile
docker-compose.yml
prometheus.yml
requirements.txt
README.md
```

## Como executar

Use Python 3.10 ou superior.

Execucao padrao, com resumo final e tabela comparativa:

```bash
python app/main.py
```

Execucao verbose, mostrando produtor, buffer e consumidor:

```bash
python app/main.py --verbose
```

Execucao local com endpoint Prometheus em `/metrics`:

```bash
pip install -r requirements.txt
python app/main.py --serve-metrics
```

Execucao local com metricas em modo continuo:

```bash
python app/main.py --serve-metrics --continuous
```

Depois acesse:

```text
http://localhost:8000/metrics
```

## Como executar com Docker Compose

```bash
docker compose up --build
```

Por padrao, o Compose usa o modo estatico, que roda a simulacao uma vez e mantem as metricas finais expostas (fica constante os gráficos do Grafana). Para ativar o modo continuo no Compose:

No arquivo docker-compose.yml:
```bash
SIMULATION_CONTINUOUS=-true
```
Servicos disponiveis:

- Aplicacao Python: `http://localhost:8000/metrics`
- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3000`

Login padrao do Grafana:

```text
usuario: admin
senha: admin
```

## O que a simulacao estática faz

- Cria um Master.
- Cria 3 Workers simulados.
- Cria 18 Pods com demandas diferentes.
- Executa um scheduler padrao simplificado que considera apenas CPU e memoria.
- Executa um scheduler customizado que considera CPU, memoria, disco e latencia.
- Usa uma thread produtora para criar/enfileirar Pods.
- Usa uma thread consumidora representando o Master/Scheduler.
- Usa um buffer compartilhado limitado.
- Usa `threading.Semaphore` para controlar espacos vazios e itens disponiveis do buffer.
- Usa `threading.Lock` como mutex para proteger o acesso ao buffer (Região Crítica).
- Mostra a alocacao final dos Pods por Worker.
- Mostra recursos usados e disponiveis em cada Worker.
- Mostra overcommit de disco quando o scheduler padrao aloca alem da capacidade.
- Mostra estatisticas finais da simulacao.
- Mostra Pods alocados validos, Pods com violacao, violacoes de latencia e motivos de rejeicao.
- Compara os dois schedulers usando os mesmos Pods e Workers.
- Gera uma tabela final lado a lado para facilitar a apresentacao.
- Exporta metricas Prometheus com labels por scheduler e Worker.

## Observabilidade

A arquitetura de observabilidade possui tres servicos no `docker-compose.yml`:

- `scheduler-simulator`: executa a simulacao Python e expoe `/metrics` na porta 8000.
- `prometheus`: coleta as metricas da aplicacao a cada 5 segundos.
- `grafana`: usa o Prometheus como datasource e carrega um dashboard inicial.

Existem dois modos de metricas:

- Modo estatico: melhor para comparacao visual rápida, pois executa a mesma simulacao fixa uma vez (com pods fixos) e compara claramente o scheduler `default` com o `custom`.
- Modo continuo: melhor para demonstracao visual no Grafana, pois executa ciclos periodicos, gera novos Pods, expira Pods antigos, libera recursos dos Workers e atualiza as metricas ao longo do tempo.

No modo continuo, cada Pod recebe uma duracao em ciclos (`duration_cycles`). A cada ciclo, a duracao dos Pods em execucao diminui. Quando chega a zero, o Pod e removido do Worker e seus recursos de CPU, memoria e disco sao liberados.

As metricas principais exportadas sao:

- `pods_total`
- `pods_allocated_total`
- `pods_valid_allocated_total`
- `pods_with_violation_total`
- `pods_pending_total`
- `worker_cpu_used`
- `worker_cpu_available`
- `worker_memory_used`
- `worker_memory_available`
- `worker_disk_used`
- `worker_disk_available`
- `worker_pods_allocated`
- `worker_disk_overcommit`
- `latency_violations_total`
- `simulation_cycle`

As metricas de scheduler usam a label `scheduler`, com valores como `default` e `custom`. As metricas por Worker tambem usam a label `worker`, por exemplo `worker="worker-a-fast"`.
