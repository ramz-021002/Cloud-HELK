# Cloud-HELK
![Alt text](docs/architecture/arch.png)
Clone the repository and start HUNTING
```
git clone https://github.com/ramz-021002/Cloud-HELK.git
```

## Introduction
This repository is taken from [HELK repository](https://github.com/Cyb3rWard0g/HELK)

I thank [Sibi Chakkaravarthy Sethuraman](https://github.com/sibichakkaravarthy), for guiding me in making the modifications and deploying HELK in cloud platforms like AWS.


## Installation
Once you clone the repository and your logs are ready to be sent to HELK using Beats, update the Kafka listener IP using 
```
export ADVERTISED_LISTENER=<PUBLIC_IP OF SERVER>
```
Once the export is successfully done, run docker-compose the same way it was used to build the HELK. This would result in re-creating the environment with a newly assigned environment variable.

```
sudo -E docker-compose -f helk-kibana-notebook-analysis-basic.yml up -d
```
For help in installation, you can visit the official [HELK](https://thehelk.com/intro.html) documentation, but make sure you clone this repository for deploying in HELK the cloud.

## Cloud deployment notes
- Set `ADVERTISED_LISTENER` to the server's **public IP** before starting the stack, otherwise Kafka clients outside the host cannot connect.
- Restrict ingress in your cloud security group/firewall. Only expose what your shippers need (Beats `5044`, Kafka `9092`) and limit them to your sender IPs. Do not leave Kibana/Nginx (`80`/`443`), Spark UI (`8080`) or ksqlDB (`8088`) open to `0.0.0.0/0`.
- Change the default Nginx basic-auth credentials in `docker/helk-nginx/htpasswd.users` before exposing the stack.

## Security / dependency status
- PostgreSQL JDBC driver in `docker/helk-jupyter` updated from `42.2.9` to `42.7.15` (fixes multiple CVEs including CVE-2022-21724 and CVE-2024-1597). The jar is now downloaded from Maven Central and verified by SHA-1.
- `rubyzip` in `docker/helk-logstash/plugins/Gemfile` bumped from `~> 1` to `~> 3.4` (GHSA-47m2-wp7j-p9vc, path traversal). It is a build-group gem used only to build the offline plugin packs.
- `json` in the same Gemfile bumped from `~> 1` to `~> 2.3` (unsafe object creation, patched in 2.3.0).
- Still outdated and worth upgrading: Elasticsearch/Logstash/Kibana `7.6.2`, Spark `2.4.5`, Kafka `2.4.1`, Nginx `1.17.9`, `elasticsearch==7.0.0` (ElastAlert), and unpinned `:latest` base images/Miniconda.
