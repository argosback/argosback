## `$ whoami`

```python
class Argos:
    role        = "DevOps Engineer & Systems Architect"
    focus       = ["CI/CD", "Infrastructure", "Security", "Programming"]
    philosophy  = "Simple systems, deep impact"

    def current_work(self):
        return {
            "canopus":     "Lightweight secrets manager",
            "pulsar":      "AWS Secrets Manager → ECS auto-redeployment",
            "registrator": "Docker service registry bridge (maintained fork)",
        }

    def reach_me(self):
        return "waldo@fayr.us"
```

---

## `$ cat tech_stack.conf`

<div align="center">

`[ Operating Systems ]`

<img src="https://skillicons.dev/icons?i=linux,apple,bsd,windows&theme=dark" />

`[ languages ]`

<img src="https://skillicons.dev/icons?i=bash,php,python,js,nodejs,go&theme=dark" />

`[ infrastructure & cloud ]`

<img src="https://skillicons.dev/icons?i=docker,aws,terraform&theme=dark" />

`[ source code managers ]`

<img src="https://skillicons.dev/icons?i=git,github,gitlab,bitbucket&theme=dark" />

`[ data ]`

<img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,redis,sqlite&theme=dark" />

</div>

---

## `$ ls -la ~/projects`

<table>
<tr>
<td width="50%" valign="top">

**`🔐`** &nbsp;[**canopus**](https://github.com/argosback/canopus) &nbsp;·&nbsp; `argosback`

```
Lightweight secrets manager inspired by
HashiCorp Vault. Self-hosted, multi-backend,
Flask-powered with Docker + AWS support.
```

`Python` `Flask` `SQLAlchemy` `Docker` `AWS`

<br/>

**`⚡`** &nbsp;[**pulsar**](https://github.com/fayrus/pulsar) &nbsp;·&nbsp; `fayrus`

```
Watches AWS Secrets Manager for changes and
force-redeploys ECS services automatically.
Runs as Lambda or one-shot CLI. Distroless.
```

`Go` `Lambda` `ECS` `EventBridge` `Docker`

</td>
<td width="50%" valign="top">

**`🔗`** &nbsp;[**registrator**](https://github.com/fayrus/registrator) &nbsp;·&nbsp; `fayrus`

```
Maintained fork of gliderlabs/registrator.
Auto-registers Docker containers with service
registries on start/stop.
Multi-arch: linux/amd64 + linux/arm64.
```

`Go` `Docker` `Consul` `etcd` `CoreDNS`

</td>
</tr>
</table>
