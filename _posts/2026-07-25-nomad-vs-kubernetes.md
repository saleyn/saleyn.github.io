---
layout: post
title: "$5 Million a Year on 150 Nodes: Is Kubernetes Worth the Cost?"
date: 2026-07-25
description: "A 150-node Kubernetes cluster costs over $5 million a year. Is Kubernetes worth it, and is Nomad a realistic alternative?"
tags: [kubernetes, nomad, cloud-costs, devops, platform-engineering, infrastructure]
---

![$5 Million a Year on 150 Nodes$]({{ '/assets/nomad-vs-kupernetes-banner.jpg' |
relative_url }})

Last month, an old friend of mine called. He's a CTO at a startup, and his
company runs a Kubernetes cluster with around 150 nodes. The annual
infrastructure and operating bill is north of $5 million.

The CEO had started asking a reasonable question: are they getting enough out of
Kubernetes to justify the cost?

My friend wasn't looking for an argument to defend the existing setup. He wanted
another opinion. In particular, he wanted to know whether moving to something
like Nomad was realistic, and whether it would make a meaningful difference.

I had looked at a similar question the year before. We were evaluating whether a
migration from Kubernetes to Nomad made sense for a different environment. I
wouldn't say the answer was obvious. Kubernetes has a lot going for it, and
replacing a working platform is never free. But the exercise did make one thing
clear: at this size, it's worth looking carefully at how much of the operating
cost comes from the platform itself, and how much comes from the people and
processes needed to keep it running.

That's what I told him. Before choosing another orchestrator, I suggested
looking at the bill in more detail.

## The cloud invoice is only part of the cost

When people talk about Kubernetes costs, they often start with the price of the
cluster. That's understandable, but it misses a large part of the picture.

The [2025 State of Production Kubernetes report from Spectro
Cloud](https://finance.yahoo.com/news/spectro-cloud-2025-state-production-120000740.html),
based on responses from 455 platform engineers and architects, found that 88% of
respondents reported an increase in total Kubernetes cost year over year. Cost
was also the most frequently reported challenge.

The less visible expense is the engineering effort.

A production Kubernetes environment can require a substantial platform team.
Depending on the number of applications, reliability requirements, security
controls, and how much infrastructure is managed internally, that might mean
several full-time engineers. At an assumed loaded salary of $150,000 per
engineer, even a team of five represents $750,000 a year before accounting for
other expenses.

There is also the time it takes to build up that expertise. Someone who knows
how to deploy an application is not necessarily ready to troubleshoot a
production networking problem, investigate a control-plane issue, or recover a
cluster after a failed upgrade.

Then there are the tools around Kubernetes: monitoring, logging, security,
GitOps, ingress, secrets management, and various integrations. Some are open
source, but they still need to be deployed, configured, upgraded, and supported.

This is why I would be careful about comparing Kubernetes with a PaaS using only
the monthly infrastructure bill. The engineering cost can change the calculation
considerably.

Some published estimates put the five-year cost of a 50–100 node Kubernetes
environment at $4.5M–$5.25M, compared with $775K–$825K for a comparable PaaS
setup. Those figures depend heavily on the assumptions behind them, especially
staffing and what is included in the PaaS price. I would not use them as a
universal benchmark, but they illustrate how different the total cost can look
from the cloud invoice alone.

For my friend's company, the first question was not whether $5 million was too
much. It was how much of that money went toward compute, how much toward the
platform team, and how much toward services and tools that had accumulated over
time.

## Is 150 nodes too small for Kubernetes?

I don't think there is a magic node count at which Kubernetes suddenly becomes
the right choice. I've seen small Kubernetes environments that made sense and
much larger ones that were difficult to operate.

Still, 150 nodes is an interesting size.

It's large enough that infrastructure automation and scheduling matter. At the
same time, it may not be large enough to justify every layer of a platform
designed to support thousands of nodes, hundreds of teams, and a large ecosystem
of operators and integrations.

The question is whether the organization is actually using those capabilities.

Kubernetes also has a maintenance cost that doesn't disappear just because the
cluster isn't enormous. There are regular version upgrades, node image updates,
CNI and CoreDNS compatibility, deprecated APIs, CRD changes, and Helm chart
maintenance. None of these tasks is especially unusual on its own. The problem
is that they accumulate, and someone has to own them.

For a large platform team, this may be routine work. For a relatively small
team, it can take a noticeable amount of time away from application development.

That was one of the things I wanted to understand in our own migration analysis:
how much of the team's time was spent delivering capabilities that users
actually needed, and how much was spent maintaining the machinery around them?

## What does the Kubernetes control plane actually cost?

Before comparing alternatives, it's worth separating the cost of Kubernetes
management from the cost of the machines running the applications.

For example, AWS EKS standard control-plane pricing is $0.10 per cluster per
hour, or roughly $73 per month. Extended support costs more, at $0.60 per hour,
or about $438 per month.

Those numbers are small compared with a $5 million annual operating budget.

Rancher is a different calculation. The open-source version is free, while
Rancher Prime provides commercial support and additional enterprise capabilities
under a paid licensing model. Third-party pricing estimates put the cost in the
range of $1,200–$3,500 per node per year, although actual enterprise pricing
depends on the agreement.

For 150 nodes, that could be a substantial expense. SUSE's hosted Rancher for
AWS has a different pricing model: $168 per month for the first 24 managed vCPUs
and $7 per additional vCPU. At 150 nodes with eight vCPUs each, that works out
to approximately $8,400 per month, or around $100,000 per year.

Here is a simplified comparison using those figures:

<table>
  <colgroup>
    <col style="width: 22%">
    <col style="width: 38%">
    <col style="width: 40%">
  </colgroup>
  <thead>
    <tr>
      <th>Solution</th>
      <th style="text-align: center">Approximate annual cost</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EKS control plane</td>
      <td style="text-align: center">$876 standard / $5,256 extended</td>
      <td>Control plane only; worker nodes are separate</td>
    </tr>
    <tr>
      <td>Rancher Prime, self-managed</td>
      <td style="text-align: center">$180K–$315K</td>
      <td>Estimated license fees; infrastructure and labor are additional</td>
    </tr>
    <tr>
      <td>SUSE Rancher for AWS</td>
      <td style="text-align: center">~$100K</td>
      <td>Based on 150 nodes with 8 vCPUs each</td>
    </tr>
    <tr>
      <td>Nomad</td>
      <td style="text-align: center">$0 license fee</td>
      <td>Open source; enterprise support is separate</td>
    </tr>
  </tbody>
</table>

The important distinction is that changing the orchestrator won't eliminate the
cost of running 150 machines. Nor will it automatically eliminate the
engineering work.

The EKS control-plane fee is almost certainly not the reason a company spends $5
million a year. The larger expenses are likely to be compute, engineering
salaries, networking, storage, monitoring, and the operational work required to
keep everything reliable.

So I wouldn't expect a migration to Nomad to save millions just by replacing
EKS. The potential savings would have to come from a simpler operating model, a
smaller infrastructure footprint, or both.

## Alternatives worth considering

I wouldn't recommend replacing Kubernetes just because another orchestrator has
a smaller footprint. A migration has its own cost, and the existing platform may
be doing things that would be expensive to reproduce.

But there are a few alternatives worth evaluating.

### Nomad

Nomad was the closest alternative in the analysis I worked on.

Its scope is narrower than Kubernetes. Nomad handles workload scheduling and
cluster management. Consul can provide service discovery and configuration,
while Vault handles secrets. Rather than having all of those capabilities built
into one platform, you compose a few smaller components.

Nomad is also relatively simple to deploy. The same binary runs on both servers
and clients, and it doesn't require an etcd cluster or a separate coordination
service.

That reduces the number of components you need to operate. It doesn't mean there
is no operational work, of course. You still have to manage the servers,
storage, networking, service discovery, and application deployment process.

Resource consumption is another difference often mentioned in comparisons.
Nomad's basic agent has a much smaller footprint than the collection of
Kubernetes components typically running on a node. Some estimates put it around
50 MB, compared with several hundred megabytes for a Kubernetes node's control
and system components. The exact comparison depends on what is included and how
the components are deployed.

I also came across a 2025 comparative study from TU Dublin ([Cardas et al., IEEE
ICITCE 2025](https://doi.org/10.1109/ICITCE65255.2025.11210789)). It compared
self-hosted Nomad with managed EKS on AWS. The authors reported up to 20% lower
request latency and a 3.6x infrastructure-cost difference in their
small-to-medium deployment tests.

There is an important qualification here: the cost comparison included a
three-server Nomad setup costing $20.15 per month against an EKS control-plane
cost of $73 per month. That's useful for comparing those particular
configurations, but it is not a demonstration that a 150-node Nomad deployment
will cost 3.6 times less than an equivalent EKS environment.

The study is still interesting, but I would want to run a workload-specific
benchmark before using those numbers in a migration proposal.

HashiCorp also publishes customer stories describing relatively small operations
teams supporting large numbers of applications. Those examples are worth
reading, although I would treat vendor-reported deployment times and staffing
numbers as examples rather than planning assumptions.

The attraction of Nomad, for me, was not a particular benchmark result. It was
the smaller set of components and the possibility of reducing the amount of
platform maintenance.

### ECS

If the company is already on AWS, ECS deserves a look too.

It removes some of the Kubernetes-specific work: there is no Kubernetes control
plane to manage, and you don't have to maintain the same collection of
components and compatibility relationships around CNI, CoreDNS, kube-proxy, and
Helm.

ECS does not necessarily reduce the EC2 bill. The same applications may still
need the same amount of compute. The possible savings are more likely to come
from reducing the engineering effort required to operate the platform.

The main disadvantage is portability. ECS is an AWS service, so it is not a
natural fit if multi-cloud or on-premises deployment is an important
requirement.

For a company that is firmly committed to AWS, though, I wouldn't dismiss it.

### Lightweight Kubernetes distributions

There are also K3s, MicroK8s, k0s, and MicroShift.

They can be useful when a full Kubernetes distribution is more than the
environment needs, particularly in edge and resource-constrained deployments.
They retain much of the Kubernetes model while reducing some of the resource
requirements.

But I would be cautious about treating a lighter distribution as a solution to
an operational problem.

If the main difficulty is maintaining a large collection of Kubernetes
integrations, charts, policies, and deployment conventions, changing
distributions may not make much difference. You could end up with a smaller
Kubernetes installation but much the same operational workload.

## A practical difference: ingress with Nomad

One of the areas I found unnecessarily complicated in our Kubernetes setup was
ingress.

We used nginx-ingress. That meant maintaining a separate deployment, service,
ConfigMap, and a collection of annotations. Each application had its own Ingress
resource, and the controller had its own monitoring and upgrade requirements.

It worked, but it was another component to maintain.

With Nomad, Traefik is a fairly natural option. It has a Nomad provider that
watches the Nomad API for service registrations and configures routing based on
service tags.

A simplified job definition looks like this:

```hcl
group "api" {
  count = 3

  network {
    port "http" {
      to = 8080
    }
  }

  service {
    name = "web-api"
    port = "http"
    tags = [
      "traefik.enable=true",
      "traefik.http.routers.web-api.rule=Host(`api.example.com`)",
      "traefik.http.routers.web-api.tls.certresolver=letsencrypt",
    ]
  }

  task "api" {
    driver = "docker"
    config {
      image = "registry.internal/web-api:latest"
      ports = ["http"]
    }
  }
}
```

Traefik reads the service tags, configures the router, and can obtain TLS
certificates through Let's Encrypt. When an allocation moves or the service
scales, Traefik updates its view of the backends.

The part I liked was that the routing configuration lived alongside the service
definition. There was less separate configuration to keep in sync.

Nginx is still an option. Nomad has an Nginx ingress Pack that can generate
configuration from service metadata and reload Nginx when it changes. That's a
perfectly reasonable approach for a team already invested in Nginx. I just
preferred Traefik because it removed some of that extra configuration-generation
machinery.

## Consul for service discovery and configuration

Consul is another part of the Nomad ecosystem that can simplify the setup.

Nomad's template mechanism can read values from Consul KV and use them to
generate configuration files or environment variables. For example:

```hcl
template {
  data = <<EOF
DATABASE_URL="{{ key "web-api/database_url" }}"
REDIS_URL="{{ key "web-api/redis_url" }}"
LOG_LEVEL="{{ key "web-api/log_level" }}"
EOF
  destination = "local/env"
  env         = true
}
```

The same mechanism can look up services in the Consul catalog:

```hcl
template {
  data = <<EOF
{{ range service "redis" }}
REDIS_ADDR="{{ .Address }}:{{ .Port }}"
{{ end }}
EOF
  destination = "local/env"
  env         = true
}
```

This gives you a fairly straightforward model: Consul stores configuration and
service information, while Nomad schedules the workloads.

Kubernetes has its own mechanisms for all of this: ConfigMaps, Secrets,
external-secrets operators, and CoreDNS, among others. They are mature and
widely used, but they also introduce additional objects and integrations to
manage.

I wouldn't say Consul makes configuration management universally better. It is
another system to operate, and you need to decide how secrets are handled, how
changes are propagated, and what happens when a dependency is unavailable. But
in a Nomad-based environment, the integration is convenient.

## Upgrades and deployments

The other thing I paid attention to during the migration analysis was how much
effort went into upgrades.

With Kubernetes, there are several moving parts: the control plane, worker
nodes, networking, DNS, ingress, and any operators or CRDs the applications
depend on. A well-run environment can automate much of this, but the
compatibility work doesn't disappear.

A failed upgrade can also have a fairly wide impact, depending on which
component fails and how the cluster is configured.

Nomad has a smaller control-plane architecture. Its servers use Raft for
consensus, and the built-in Autopilot functionality helps manage server
membership and replacement. Upgrades still need to be planned and tested, but
there are fewer separate control-plane components involved.

For application deployments, Nomad provides controls in the job specification:

```hcl
job "web-api" {
  update {
    max_parallel     = 1
    health_check     = "checks"
    min_healthy_time = "10s"
    healthy_deadline = "5m"
    auto_revert      = true
    canary           = 1
  }

  # ...
}
```

A few settings are particularly useful:

- `max_parallel = 1` limits how many allocations are updated at once.
- `canary = 1` starts a new allocation before the old version is fully replaced.
- `auto_revert = true` tells Nomad to revert the deployment if it fails
  according to the configured checks.

These settings don't guarantee that a deployment can't cause an outage. A bad
application version can still affect shared dependencies, and a failed health
check is only useful if the check reflects actual application health.

But they do give the operator a fairly direct way to control rollout behavior
without assembling a separate deployment strategy.

That was one of the more appealing aspects of Nomad: a lot of the behavior is
described in the job file itself.

## What you give up

Nomad is not a drop-in replacement for Kubernetes, and I wouldn't want to leave
that impression.

The Kubernetes ecosystem is much larger. There are operators, CRDs, Helm charts,
and integrations for almost every infrastructure component you can think of.
With Nomad, you may have to build a simpler solution yourself or run a service
outside the scheduler.

The community is smaller too. When you run into an unusual problem, there are
fewer examples and fewer people who have probably encountered exactly the same
issue.

There is also still a learning curve. You need to understand HCL, Consul,
service discovery, Traefik, and distributed scheduling. Nomad reduces the
surface area, but it doesn't remove the need for operational expertise.

And there are cases where Kubernetes is simply the better choice. If you rely
heavily on operators, need a particular Kubernetes-native integration, or have a
platform team that already operates Kubernetes efficiently, the cost of
switching may outweigh the benefits.

The same applies if the organization expects to grow significantly or has
requirements that depend on Kubernetes' broader ecosystem.

I wouldn't migrate just to get a smaller cluster agent.

## What the numbers looked like in our analysis

In the workload model we used, the projected compute spend went from
approximately $4,800 to $2,900 per month.

That's a reduction of about 40%. It came from two assumptions: less resource
overhead from the platform components and the ability to right-size some
instances because the scheduler needed less headroom.

I would not apply that percentage to another environment without measuring it.
The result depends on the workload, instance types, utilization, and how much
spare capacity the original cluster was carrying.

We also estimated that the team could reduce the amount of time spent on cluster
maintenance from around 40% to something closer to 10%. That was potentially
more valuable than the direct compute savings.

Those numbers were projections, not results from a completed migration. The
important point was that the potential benefit wasn't limited to a smaller
control plane. It was the possibility of spending less engineering time
maintaining infrastructure and more time working on the applications.

That is the part I would want to validate before making a decision.

## What I told my friend

I suggested starting with three questions.

**First: how much of the $5 million is actually people and platform overhead?**

The EKS control-plane fee is small. Replacing it won't make a meaningful
difference to a $5 million annual bill by itself. If a large part of the expense
is a platform team maintaining Kubernetes and its surrounding tools, then a
simpler operating model might be worth investigating.

But the team should measure this rather than assume that Nomad will
automatically reduce staffing requirements.

**Second: are they using the parts of Kubernetes that justify its complexity?**

If they rely on operators, custom scheduling, sophisticated policy enforcement,
or integrations that would be difficult to reproduce elsewhere, Kubernetes may
be the right platform.

If most workloads are ordinary services running in containers, the organization
may be paying to maintain capabilities it rarely uses. ECS or Nomad might be
sufficient.

**Third: what is the actual cost and risk of migrating?**

A migration means more than moving application definitions. There are deployment
pipelines, monitoring, networking, secrets, service discovery, operational
procedures, and the team's accumulated knowledge to consider.

I'd start with a representative set of services, run them on the alternative
platform, and compare the results. Measure resource consumption, deployment
time, failure recovery, and the amount of engineering effort required to operate
the environment. Only then would I build a business case around a full
migration.

My friend listened and then asked whether I thought they were spending too much.

I don't think the $5 million number alone answers that question. A company with
150 nodes can have perfectly reasonable reasons for spending that much. But it
should be able to explain where the money goes and what it gets in return.

If most of the effort is going into maintaining the platform rather than
improving the product, it's probably time to look at the architecture again.

Kubernetes may still turn out to be the right answer. The important thing is to
make that decision based on the actual workload and operating cost, not on the
assumption that every company needs the same platform.