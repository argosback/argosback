## `$ whoami`

```python
class Argos:
    role        = "DevOps Engineer & Systems Architect"
    focus       = ["CI/CD", "Infrastructure", "Security", "Programming"]
    philosophy  = "Simple systems, deep impact"

    def current_work(self):
        return {
            "registrator": "Docker service registry bridge (maintained fork)",
            "syncret":     "AWS Secrets Manager changes → dependent secrets & ECS redeploys",
        }

    def reach_me(self):
        return "waldo@fayr.us"
```

---

## `$ cat tech_stack.conf`

<div align="center">

`[ operating systems ]`

<img src="https://skillicons.dev/icons?i=linux,apple,bsd,windows&theme=dark" />
<br/>

`[ languages ]`

<img src="https://skillicons.dev/icons?i=go,bash,python,php,js,nodejs&theme=dark" />
<br/>

`[ infrastructure & cloud ]`

<img src="https://skillicons.dev/icons?i=docker,aws,terraform,githubactions&theme=dark" />
<br/>

`[ source code managers ]`

<img src="https://skillicons.dev/icons?i=git,github,gitlab,bitbucket&theme=dark" />
<br/>

`[ data ]`

<img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,redis,sqlite&theme=dark" />
</div>

---

## `$ ls -la ~/projects`

<table>
<tr>
<td width="50%" valign="top">

**`🔗`** &nbsp;[**registrator**](https://github.com/fayrus/registrator) &nbsp;·&nbsp; `fayrus`

```
Maintained fork of gliderlabs/registrator.
Auto-registers Docker containers with service
registries on start/stop. Multi-arch images,
scanned before every release.
```

`Go` `Docker` `Consul` `etcd` `CoreDNS` `ZooKeeper`

[`playground`](https://github.com/fayrus/registrator-playground) · [`good first issues`](https://github.com/fayrus/registrator/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

</td>
<td width="50%" valign="top">

**`⚡`** &nbsp;[**syncret**](https://github.com/fayrus/syncret) &nbsp;·&nbsp; `fayrus`

```
Reacts to AWS Secrets Manager rotations and
changes: syncs dependent secrets, redeploys
ECS services, notifies Google Chat or Slack.
Runs as a minimal Lambda container.
```

`Go` `Lambda` `Secrets Manager` `ECS` `EventBridge`

[`playground`](https://github.com/fayrus/syncret-playground)

</td>
</tr>
</table>

---

## `$ git log --contributors`

Contributions are welcome. Issues labeled [`good first issue`](https://github.com/fayrus/registrator/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and [`help wanted`](https://github.com/fayrus/registrator/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) in registrator describe exactly what to change and how to test it.
