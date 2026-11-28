Мониторинг сетевого трафика и автоматическая временная блокировка аномальных IPv4-источников с использованием OSKen и OpenFlow 1.3.

Команда: pytest -q
Результат: 23 passed

Контроллер периодически отправляет OFPFlowStatsRequest. Ответы сопоставляются по xid, multipart-ответы объединяются. Тайм-аут составляет три интервала опроса.
Скорости вычисляются по формулам: 
PPS = max(0, Δpackets) / Δt
BPS = 8 * max(0, Δbytes) / Δt

Для новых и пересозданных потоков скорость равна нулю.
Удалённые потоки не учитываются. Статистика агрегируется
по IP-адресам источников независимо для каждого
коммутатора.

Результаты экспортируются в runtime/metrics.json.

Интеграционный тест

Команда: 

Терминал 1:
osken-manager --ofp-tcp-listen-port 6653 tasks/task_1/task.py
Терминал 2:
sudo mn -c
sudo "$(which python3)" tests/integration/check_live.py --task 1
Результат:
PASS: basic IPv4 connectivity
PASS: measured traffic, max observed pps=210.89

Пример метрик при интенсивном трафике

Команда:

Терминал 2:
sudo "$(which python3)" tasks/task_1/mininet_cli.py

Mininet:
pingall
h1 ping -i 0.01 -c 2000 10.0.0.4

Терминал 3:
watch -n 0.5 cat runtime/metrics.json

Результат:
{
  "generated_at": "2026-11-28T16:36:34.621367+00:00",
  "switches": {
    "1": {
      "monotonic_timestamp": 20568.150207621,
      "sources": {
        "10.0.0.1": {
          "packets": 3638,
          "bytes": 356524,
          "pps": 63.118,
          "bps": 49484.177
        },
        "10.0.0.2": {
          "packets": 9,
          "bytes": 882,
          "pps": 0.0,
          "bps": 0.0
        },
        "10.0.0.3": {
          "packets": 9,
          "bytes": 882,
          "pps": 0.0,
          "bps": 0.0
        },
        "10.0.0.4": {
          "packets": 3638,
          "bytes": 356524,
          "pps": 63.118,
          "bps": 49484.177
        }
      },
      "top_talkers": [
        {
          "src_ip": "10.0.0.1",
          "pps": 63.118
        },
        {
          "src_ip": "10.0.0.4",
          "pps": 63.118
        },
        {
          "src_ip": "10.0.0.2",
          "pps": 0.0
        },
        {
          "src_ip": "10.0.0.3",
          "pps": 0.0
        }
      ],
      "blocked": []
    }
  }

PolicyEngine проверяет корректность конфигурации
и принимает решение при pps > max_pps.

Блокировки хранятся независимо для каждого коммутатора
и IP-адреса. Повторная блокировка до истечения срока
не производится.

Для блокировки устанавливается OFPFlowMod:

| Параметр | Значение |
|---|---|
| priority | 300 |
| eth_type | 0x0800 |
| ipv4_src | IP источника |
| instructions | [] |
| hard_timeout | block_seconds |

Правило автоматически удаляется по истечении
hard_timeout. ARP и другие IPv4-источники не блокируются.

Активные блокировки экспортируются в поле blocked.
